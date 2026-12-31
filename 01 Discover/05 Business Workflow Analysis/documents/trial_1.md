# Business workflow analysis: Talentra

## 1. Document details

| Detail | Value |
| --- | --- |
| Project | Talentra |
| Source document | Talentra-Database-Design-Hackathon-Docket.pdf, Hackathon Project Docket, NOT STATED |
| OSG version used | 1.0 (Dec 29, 2026) |
| Prepared by | Gemini Neon, step5_trial_1 |
| Reviewed by | NOT REVIEWED |
| Document version | 0.1 (Trial 1) |

## 2. Requirement in numbers

Talentra is a unified operational and analytical job search and demand management platform built for Northbridge Workforce Systems to replace fragmented legacy hiring channels at a target scale of 10 million candidate profiles. It serves candidates, gig workers, employers, recruiters, freelance consultants, campus placement officers (TPOs), and administrators across eight hiring categories led by a gig marketplace. The biggest gaps are the missing Docket Sections 8, 10, and 12 (leaving KPIs, latency targets, and RTO unstated), unstated external integration failure and idempotency policies, and internal Docket conflicts over module phase ownership and Tier 2 placement of core workflows.

| ID | Count | Number |
| --- | --- | --- |
| Q1 | Modules | 11 |
| Q2 | Sub-modules | 4 |
| Q3 | Features | 26 |
| Q4 | Functional requirements | 30 |
| Q5 | Stakeholders | 7 |
| Q6 | Actors | 21 |
| Q7 | Roles | 9 |
| Q8 | Workflows | 12 |
| Q9 | Business requirements | 6 |
| Q10 | Business rules | 16 |
| Q11 | Data entities | 26 |
| Q12 | Non-functional requirements (Q13 to Q17 added) | 19 |
| Q13 | Scalability requirements | 2 |
| Q14 | Compliance requirements | 4 |
| Q15 | Security requirements | 5 |
| Q16 | User experience requirements | 2 |
| Q17 | Multi-tenancy requirements | 6 |
| Q18 | Laws and standards | 0 |
| Q19 | Total items (Q1 to Q12 added) | 187 |
| Q20 | Items STATED | 160 |
| Q21 | Items INFERRED | 12 |
| Q22 | Items CONFLICTING | 15 |
| Q23 | Open gaps | 28 |

## 3. Functional requirements

### 3.1 Modules and features (F1)

#### Modules and sub-modules (F1.1, F1.2)

| ID | Name | Belongs to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| MOD-01 | Master data | Whole system | STATED | Section 7, p. 6 | Common Phase 1 module owned by Team. |
| MOD-02 | Profile | Whole system | STATED | Section 7, p. 6 | Common Phase 1 module owned by Team. |
| MOD-03 | Jobs and Applications | Whole system | STATED | Section 7, p. 6 | Common Phase 1 module owned by Team. |
| MOD-04 | Administration | Whole system | CONFLICTING | Section 7, p. 6; Section 7 B50, p. 10 | Section 7 module table assigns credentials, consent records, identity sessions, audit trail, and blocking lists to Member A in Phase 2, whereas Phase 4 Milestone 15 B50 assigns them as shared team items owned by Team. |
| MOD-05 | Organisation and account | Whole system | STATED | Section 7, p. 6; Section 7 B25, p. 8 | Individual Phase 2 module owned by Member B. |
| MOD-06 | Gig marketplace | Whole system | CONFLICTING | Section 7, p. 6; Section 7 B26, p. 8 | Section 7 module table lists Gig marketplace as Phase 3 (Member C), whereas Phase 2 Milestone 7 B26 places it in Phase 2 (Member C). |
| MOD-07 | Licences, seats, devices and sessions | Whole system | STATED | Section 7, p. 6; Section 7 B36, p. 9 | Individual Phase 3 module owned by Member A. |
| MOD-08 | Sourcing and consultant requests | Whole system | STATED | Section 7, p. 6; Section 7 B37, p. 9 | Individual Phase 3 module owned by Member B. |
| MOD-09 | Subscriptions, wallet, payments and download history | Whole system | STATED | Section 7, p. 6; Section 7 B38, p. 9 | Individual Phase 3 module owned by Member C. |
| MOD-10 | Notifications, preferences and community | Whole system | CONFLICTING | Section 7, p. 6; Section 7 B48, p. 10 | Section 7 module table lists this as an Individual Phase 3 module owned by an assigned member, whereas Phase 4 Milestone 15 B48 places it in Phase 4 owned by Team. |
| MOD-11 | Analytics layer and reporting marts | Whole system | CONFLICTING | Section 7, p. 6; Section 7 B49, p. 10 | Section 7 module table lists this as an Individual Phase 3 module owned by an assigned member, whereas Phase 4 Milestone 15 B49 places it in Phase 4 owned by Team. |
| SUB-01 | Candidate Resumes, Assessments and Projects | MOD-02 | INFERRED | Section 4, p. 3; Section 7, p. 6 | Inferred sub-module grouping resume versions/templates, self-assessments, projects, and completion scoring within Profile. |
| SUB-02 | Gig Fulfilment Handoff and Earnings Reconciliation | MOD-06 | INFERRED | Section 2, p. 2; Section 6, p. 5 | Inferred sub-module isolating the external gig fulfilment handoff, status reconciliation, earnings boundary, and post-completion ratings. |
| SUB-03 | Wallet, Credits and Profile Download Ledger | MOD-09 | INFERRED | Section 4, p. 3; Section 5 RG10, p. 4; Section 7, p. 6 | Inferred sub-module grouping wallet balances, recharges, credit consumption, refunds, invoices, and append-only profile download history. |
| SUB-04 | Support Tickets, FAQs and Community | MOD-10 | INFERRED | Section 2, p. 2; Section 4, p. 3; Section 7, p. 6 | Inferred sub-module grouping helpdesk tickets, FAQs, community posts/reactions, and referral events inside MOD-10. |

#### Features (F1.3)

| ID | Feature | Module | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| FEA-01 | Reference Master Data and Multilingual UI Translation Lookup | MOD-01 | STATED | Section 4, p. 3; Section 5 RG3 & RG7, p. 4 | Lookup tables with code, language-specific display name, active flag, sort order, and UI translation keys. |
| FEA-02 | Candidate Registration and Consent Capture | MOD-04 | STATED | Section 2, p. 2; Section 4, p. 3; Section 6, p. 5 | Account creation, consent recording, and optional national identity verification token storage. |
| FEA-03 | User Authentication, Device Registration, and Session Limit Enforcement | MOD-07 | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG2 & RG9, p. 4 | Login validation, device registration, concurrent session cap enforcement, and breach auditing. |
| FEA-04 | Active Session and Device Revocation | MOD-07 | STATED | Section 4, p. 3; Section 5 RG9, p. 4; Section 7 B36, p. 9 | Auditable revocation of devices or active sessions to release licensed device slots. |
| FEA-05 | Candidate Profile Management and Completion Scoring | MOD-02 | STATED | Section 2, p. 2; Section 4, p. 3 | Core candidate details, education, experience, skills, languages, projects, activity log, and completion score. |
| FEA-06 | Candidate Resume Creation, Versioning, and Self-Assessment | SUB-01 | CONFLICTING | Section 2, p. 2; Section 4, p. 3 | Section 2 lists resume creation and self-assessment under Core Workflows, whereas Section 4 places resume versions/templates and assessments/scores in Tier 2 Expected domains. |
| FEA-07 | Job Search and Application Submission | MOD-03 | STATED | Section 2, p. 2; Section 4, p. 3 | Multi-category job search, application submission with questionnaire responses, and search/application history. |
| FEA-08 | Application Pipeline Status Tracking and Progression | MOD-03 | STATED | Section 2, p. 2; Section 4, p. 3 | End-to-end tracking across applied, shortlisted, interviewed, offered, joined, and rejected stages. |
| FEA-09 | Employer and Client Organisation Registration and Verification | MOD-05 | STATED | Section 2, p. 2; Section 4, p. 3; Section 6, p. 5 | Company registration, hierarchy, tax/registration identifiers, and external verification status. |
| FEA-10 | Recruiter Mapping to Employer Organisation | MOD-05 | STATED | Section 3, p. 2; Section 4, p. 3; Section 7 B34, p. 8 | Effective-dated recruiter-to-organisation mapping enforcing own-company requirement visibility. |
| FEA-11 | Job Requirement Creation, Consultant Openness Configuration, and Publishing | MOD-03 | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG2 & RG3, p. 4 | Creation, validation, consultant-open flag setting, and publication of job requirements. |
| FEA-12 | Job Requirement Screening Questionnaire Creation and Attachment | MOD-03 | STATED | Section 2, p. 2; Section 7, p. 6 | Authoring screening questionnaires and attaching them to job requirements. |
| FEA-13 | Candidate Sourcing, Profile View/Download Logging, and Shortlisting | MOD-08 | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG10, p. 4 | Recruiter/employer candidate discovery, block-aware filtering, shortlisting, and append-only view/download logs. |
| FEA-14 | Bulk Candidate Outreach Campaign Execution | MOD-08 | STATED | Section 2, p. 2; Section 7 B37, p. 9 | Creation of bulk outreach batches and recipient tracking with credit deduction. |
| FEA-15 | Consultant Sourcing Request Submission and Employer Approval or Decline | MOD-08 | STATED | Section 2, p. 2; Section 3, p. 2; Section 4, p. 3 | Consultant sourcing requests gated by consultant openness and employer accept/decline workflow. |
| FEA-16 | Blocking of Employers, Recruiters, Consultants, and Users | MOD-04 | CONFLICTING | Section 2, p. 2; Section 3, p. 2; Section 4, p. 3 | Section 2 lists blocking as a Core Workflow and Section 3 mandates it as a privilege rule, whereas Section 4 places blocking lists in Tier 2 Expected domains. |
| FEA-17 | Subscription Plan Management, Licence Provisioning, and Seat Allocation | MOD-09 | STATED | Section 4, p. 3; Section 5 RG9 & RG10, p. 4; Section 7, p. 6 | Plans, non-overlapping subscription periods, renewals, cancellations, licence caps, and seat allocation. |
| FEA-18 | Wallet Recharge and Payment Gateway Order Processing | SUB-03 | STATED | Section 2, p. 2; Section 4, p. 3; Section 6, p. 5 | Payment order initiation, gateway status reconciliation, and invoice generation without storing card/bank data. |
| FEA-19 | Credit Consumption, Append-Only Wallet Ledger, and Refund/Invoice Recording | SUB-03 | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG10, p. 4 | Append-only credit deductions for postings, profile downloads, and outreach, plus append-only corrections/refunds. |
| FEA-20 | Notification Preferences, Job Alerts, and Multi-Channel Delivery Tracking | MOD-10 | STATED | Section 2, p. 2; Section 4, p. 3; Section 6, p. 5 | Alert/notification/language/privacy preferences and delivery status logging via external providers. |
| FEA-21 | Support Ticket Submission and FAQ Management | SUB-04 | CONFLICTING | Section 2, p. 2; Section 4, p. 3 | Section 2 lists support tickets and FAQs as a Core Workflow, whereas Section 4 places them in Tier 2 Expected domains. |
| FEA-22 | Gig Worker Profile, Availability, and Charge Rate Management | MOD-06 | STATED | Section 2, p. 2; Section 4, p. 3 | Separate gig worker profile with availability windows, service offerings, and fixed/rate-based pricing. |
| FEA-23 | Gig Request Creation, One-Way Gig Application, and Requester Selection | MOD-06 | STATED | Section 2, p. 2; Section 4, p. 3; Section 7 B35, p. 8 | Gig request creation with date windows and pricing, one-way worker applications, overlap check, and accept/reject. |
| FEA-24 | Gig External Fulfilment Handoff, Status Reconciliation, Earnings Tracking, and Rating | SUB-02 | STATED | Section 2, p. 2; Section 4, p. 3; Section 6, p. 5 | External handoff reference storage, status and earnings reconciliation, and requester rating of completed gigs. |
| FEA-25 | Gig Requester Favourite and Blacklist Management | MOD-06 | STATED | Section 2, p. 2; Section 4, p. 3 | Requester-maintained favourite and blacklisted gig worker lists. |
| FEA-26 | Sensitive Action Audit Trail and System Error Logging | MOD-04 | STATED | Section 3, p. 2; Section 4, p. 3; Section 5 RG4, p. 4 | Append-only audit log for sensitive actions and system error logging. |

#### Functional requirements (F1.4, F1.5, F1.6)

| ID | Feature | The system shall | Priority | Acceptance criterion | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-01 | FEA-01 | Store all fixed enumerations in master lookup tables with code, language-specific display name, active flag, and sort order, and resolve UI labels by key with fallback to the default language. | Must | Every enumeration references a lookup table with zero free-text enum columns, and missing language keys fall back to the default language without exposing raw keys. | STATED | Section 5 RG3 & RG7, p. 4 | Applies across all modules. |
| FR-02 | FEA-02 | Register a candidate account with a unique lowercase email (up to 254 characters), E.164 phone number with separate country field, hashed credentials, and consent record, while blocking any recruiter attempt to register a candidate on their behalf. | Must | Valid candidate self-registration creates an account and consent record; duplicate email or recruiter-initiated candidate registration is rejected at the database or access layer. | STATED | Section 3, p. 2; Section 4, p. 3; Section 5 RG3, p. 4 | Enforces no-proxy-registration rule. |
| FR-03 | FEA-03 | Authenticate users, register devices, and enforce via database constraints or transactional locking at login that active (non-expired, non-revoked) sessions do not exceed the licence's maximum devices per user. | Must | Concurrent logins exceeding the licence's maximum devices per user are rejected by the database/transaction lock; active session count never exceeds the positive-integer licence cap. | STATED | Section 5 RG2 & RG9, p. 4; Section 7 B45, p. 9 | Concurrency control mandatory at DB layer. |
| FR-04 | FEA-03 | Record every attempt to exceed the licensed device limit in the append-only audit trail. | Must | A login blocked by the device limit creates an immutable audit record containing actor, device identifier, and UTC timestamp. | STATED | Section 5 RG9, p. 4 | Linked to WF-12. |
| FR-05 | FEA-04 | Revoke a registered device or active session, immediately excluding it from the active device count and recording an append-only audit event. | Must | After revocation, the session end time is stamped, active session count decrements by one, and an immutable audit entry is written. | STATED | Section 5 RG9, p. 4 | Linked to WF-12. |
| FR-06 | FEA-05 | Create and update candidate profiles (personal details, contact details, education, work experience, skills, languages, profile projects) and compute profile completion score. | Must | All mandatory profile domains persist with UTF-8 encoding and audit columns (`created_at`, `created_by`, `updated_at`, `updated_by`), and completion score updates after profile changes. | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG4, p. 4 | Core candidate onboarding. |
| FR-07 | FEA-06 | Allow candidates to create versioned resumes using templates and complete self-assessments with stored scores. | Should | A candidate can save multiple resume versions linked to templates and submit an assessment that persists a numeric score. | CONFLICTING | Section 2, p. 2; Section 4, p. 3 | Core Workflow in Section 2 vs Tier 2 Expected in Section 4. |
| FR-08 | FEA-07 | Allow candidates to search published job requirements across all eight job categories and submit applications with questionnaire answers, recording search and application history. | Must | Only published job requirements appear in search results; submitting an application persists an application record in `applied` status and logs history. | STATED | Section 2, p. 2; Section 4, p. 3 | Covers WF-02. |
| FR-09 | FEA-08 | Transition and display job applications across the pipeline stages (`applied`, `shortlisted`, `interviewed`, `offered`, `joined`, `rejected`). | Must | Authorized actors can update application status to any valid lookup stage, and the candidate sees the current status in real time. | STATED | Section 2, p. 2; Section 4, p. 3 | Exact transition constraints logged in GAP-14. |
| FR-10 | FEA-09 | Register employer and client organisations with company details, locations, organisation hierarchy, account administrators, and country/type-coded tax and registration identifiers, and record verification status from the external verification service. | Must | Organisation record persists with non-null verification status and country/type-coded tax identifiers; unverified employers cannot publish jobs until verified (verification gate detail in GAP-08). | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG3, p. 4; Section 6, p. 5 | Covers WF-03. |
| FR-11 | FEA-10 | Maintain effective-dated recruiter-to-organisation mappings and enforce at the database or access layer that a recruiter only views and acts on job requirements assigned to their own company. | Must | A query or update by a recruiter targeting another company's job requirement returns zero rows or raises an access-denied error. | STATED | Section 3, p. 2; Section 4, p. 3; Section 7 B34, p. 8 | Enforces BR-02. |
| FR-12 | FEA-11 | Create, edit, and publish job requirements with positions, requirements, publish state, check-constrained date and salary ranges (`end >= start`, `min <= max`), and a non-null boolean flag for consultant openness. | Must | Invalid date or salary ranges are rejected by database check constraints; published job requirements store explicit `is_open_to_consultants` boolean state. | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG2 & RG3, p. 4 | Covers WF-03. |
| FR-13 | FEA-12 | Create screening questionnaires and attach them to specific job requirements. | Must | An employer or mapped recruiter can create a questionnaire and link it to a job requirement so candidates receive its questions upon applying. | STATED | Section 2, p. 2; Section 7, p. 6 | Covers WF-04. |
| FR-14 | FEA-13 | Enable employers and recruiters to search, view, shortlist, bookmark, and download candidate profiles while excluding candidates who blocked them, and write append-only view and download history with credit deductions. | Must | Blocked candidates never appear in search or view results for the blocked party; every profile view and download appends an immutable history record with actor, candidate, UTC timestamp, and credit deduction. | STATED | Section 2, p. 2; Section 3, p. 2; Section 4, p. 3; Section 5 RG10, p. 4 | Covers WF-05 & WF-07. |
| FR-15 | FEA-14 | Create bulk outreach batches targeting multiple non-blocked candidates, store individual recipient records, deduct outreach credits, and dispatch messages via external notification providers. | Must | Outreach batch excludes blocked candidates, records one recipient row per targeted candidate, appends a wallet credit deduction entry, and stores delivery status. | STATED | Section 2, p. 2; Section 7 B37, p. 9 | Covers WF-05 & WF-08. |
| FR-16 | FEA-15 | Permit consultants to submit sourcing requests only for job requirements where consultant openness is true, and allow the owning employer to accept or decline each request. | Must | Sourcing requests against non-consultant-open jobs are rejected at the database/access layer; employer decision updates request status to `accepted` or `declined`. | STATED | Section 2, p. 2; Section 3, p. 2; Section 4, p. 3; Section 7 B46, p. 9 | Covers WF-06. |
| FR-17 | FEA-16 | Allow candidates to block specific employers, recruiters, or consultants (and support user/company blocking) and enforce at the database or access layer that a blocked party cannot see the candidate. | Must | Once a blocking entry is active, all profile search, view, sourcing, and outreach queries executed by the blocked party return zero rows for that candidate. | CONFLICTING | Section 2, p. 2; Section 3, p. 2; Section 4, p. 3; Section 7 B59, p. 10 | Mandatory rule in Section 3 vs Tier 2 Expected in Section 4. |
| FR-18 | FEA-17 | Manage subscription plans, entitlements, non-overlapping subscription periods per licence (enforced by database constraint or exclusion rule), renewals, cancellations, positive-integer licence caps, and seat allocations. | Must | Overlapping subscription periods for the same licence or non-positive user/device caps are rejected by database constraints. | STATED | Section 4, p. 3; Section 5 RG9 & RG10, p. 4; Section 7 B47, p. 9 | Covers licence/subscription governance. |
| FR-19 | FEA-18 | Process wallet recharge and subscription payment orders via the external payment gateway, storing only transaction references, status, fixed-precision amounts with currency code, and invoices without storing card or bank data. | Must | Payment orders store gateway reference, status, decimal amount, and currency code; schema contains zero columns for raw card or bank account numbers. | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG3, p. 4; Section 6, p. 5 | Covers WF-08. |
| FR-20 | FEA-19 | Maintain payment and wallet ledgers as strictly append-only records for recharges, credit consumptions (postings, profile downloads, outreach), refunds, and corrections referencing original entries. | Must | UPDATE and DELETE statements on payment and wallet ledger tables are denied for application roles; corrections insert a new offsetting row referencing the original entry ID. | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG10, p. 4 | Enforces BR-12. |
| FR-21 | FEA-20 | Store notification, job alert, language, and privacy preferences, dispatch alerts via external email/SMS/messaging providers, and store delivery status without retaining message bodies longer than required for audit. | Must | Outbound notifications respect user channel/privacy preferences and persist provider delivery status without indefinite message body storage. | STATED | Section 2, p. 2; Section 4, p. 3; Section 6, p. 5 | Covers WF-09. |
| FR-22 | FEA-21 | Allow users to create and track support tickets and view published FAQs. | Should | A submitted ticket persists with an initial open status and actor reference; published FAQs are retrievable by active flag and UI language. | CONFLICTING | Section 2, p. 2; Section 4, p. 3 | Core Workflow in Section 2 vs Tier 2 Expected in Section 4. |
| FR-23 | FEA-22 | Store a separate gig worker profile distinct from permanent and temporary candidate profiles, capturing availability windows, service offerings, and fixed or rate-based charge rates with currency code. | Must | Gig worker profile resides in its own entity linked to the user without overwriting permanent/temporary candidate profile fields, with decimal rate and currency code. | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG3, p. 4 | Covers WF-11. |
| FR-24 | FEA-23 | Create project-based gig requests with check-constrained start/end windows and defined fixed or rate-based price, accept one-way gig worker applications, and record requester acceptance or rejection. | Must | Invalid gig windows (`end < start`) are rejected; bidirectional requester-to-worker bidding is disallowed; requester can transition application to `accepted` or `rejected`. | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG2, p. 4 | Covers WF-11. |
| FR-25 | FEA-23 | Enforce at the database layer that accepted gig assignment windows cannot overlap for the same gig worker. | Must | Accepting a second gig whose start/end window overlaps an existing accepted assignment for the same gig worker is rejected by a database constraint or transactional lock. | STATED | Section 7 B35, p. 8 | Enforces BR-09. |
| FR-26 | FEA-24 | Store the external gig fulfilment handoff reference upon gig acceptance, reconcile assignment status and earnings (estimated, total, projected) from the external fulfilment system, and allow the requester to rate completed gigs. | Must | Accepted gig persists an external handoff reference, updates reconciled status and decimal earnings fields from external payloads, and accepts a requester rating only after completion. | STATED | Section 2, p. 2; Section 4, p. 3; Section 6, p. 5 | Covers WF-11. |
| FR-27 | FEA-25 | Allow gig requesters to maintain favourite and blacklisted gig worker lists and prevent blacklisted workers from being assigned to that requester's gigs. | Must | Requester can add or remove gig workers from favourite or blacklist entries; blacklisted workers are flagged or blocked from selection by that requester. | STATED | Section 2, p. 2; Section 4, p. 3 | Covers WF-11. |
| FR-28 | FEA-26 | Write an append-only audit record for every sensitive action and log system errors, denying UPDATE and DELETE privileges on audit records to application users. | Must | Every sensitive action appends an immutable audit row; application-role UPDATE/DELETE attempts on the audit table fail with permission denied. | STATED | Section 3, p. 2; Section 4, p. 3; Section 5 RG4 & RG9, p. 4 | Cross-cutting requirement. |
| FR-29 | FEA-02 | Integrate with the external identity verification service to record verification outcome and token without storing raw national identity numbers in clear text. | Must | Verification record persists only outcome code and external token; raw national ID numbers are never stored in clear text. | STATED | Section 6, p. 5 | Enforces BR-15. |
| FR-30 | FEA-05 | Record candidate activity events (login, profile update, resume download) in a candidate activity log. | Should | Each candidate login, profile edit, and resume download appends an activity log record with candidate ID, event type, and UTC timestamp. | STATED | Section 4, p. 3 | Supports retention and analytics. |

### 3.2 Roles and actors (F2)

#### Stakeholders (F2.1)

| ID | Stakeholder | Status | Source | Note |
| --- | --- | --- | --- | --- |
| STK-01 | Northbridge Workforce Systems (Platform Owner and Sponsor) | STATED | Section 1, p. 1–2 | Operates legacy systems and sponsors unified Talentra platform. |
| STK-02 | Candidates and Gig Workers | STATED | Section 1, p. 2; Section 2, p. 2 | Job seekers across permanent, staffing, campus, apprentice, and gig categories. |
| STK-03 | Employer and Client Organisations | STATED | Section 1, p. 2; Section 2, p. 2 | Hiring companies and gig requesters posting demand and paying for subscriptions/credits. |
| STK-04 | Internal Recruiters | STATED | Section 1, p. 2; Section 3, p. 2 | Company-mapped recruiters sourcing candidates and managing hiring pipelines. |
| STK-05 | Freelance Consultants | STATED | Section 2, p. 2; Section 3, p. 2 | Marketplace recruiters sourcing candidates for consultant-open job requirements. |
| STK-06 | Campus Placement Officers (TPOs) | STATED | Section 1, p. 2; Section 3, p. 2 | Institutional officers coordinating campus and fresher hiring. |
| STK-07 | Platform and Account Administrators | STATED | Section 1, p. 2; Section 3, p. 2 | Super Admins, Admins, and Account Admins governing access, verification, and licences. |

#### Actors (F2.2, F2.3, F2.6)

| ID | Actor | Actor type | Roles held | Goal | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ACT-01 | Super Admin | Person | ROL-01 | Govern platform-wide security, roles, licences, master data, and audit oversight. | STATED | Section 3, p. 2 | Highest platform privilege. |
| ACT-02 | Admin | Person | ROL-02 | Verify employer/client organisations, maintain master data and FAQs, and resolve support tickets. | STATED | Section 3, p. 2 | Operational platform administrator. |
| ACT-03 | Account Admin | Person | ROL-03 | Manage employer organisation profile, hierarchy, recruiter mapping, subscriptions, licences, seats, and wallet. | STATED | Section 3, p. 2; Section 4, p. 3 | Tenant-level administrator. |
| ACT-04 | Guest | Person | ROL-04 | Browse public job listings and FAQs and initiate registration. | STATED | Section 3, p. 2 | Unauthenticated visitor. |
| ACT-05 | Candidate | Person | ROL-05 | Register, build profile/resume, take self-assessments, search and apply for jobs or gigs (via separate gig profile), block unwanted parties, and track status. | STATED | Section 2, p. 2; Section 3, p. 2 | Includes gig worker persona when gig profile is active. |
| ACT-06 | Employer | Person | ROL-06 | Register organisation, post job and gig requirements, attach questionnaires, review applications, approve consultants, rate completed gigs, and manage wallet usage. | STATED | Section 2, p. 2; Section 3, p. 2 | Includes gig requester persona. |
| ACT-07 | Recruiter | Person | ROL-07 | Source candidates, run bulk outreach, download profiles, and advance pipeline for own-company job requirements. | STATED | Section 2, p. 2; Section 3, p. 2 | Restricted to mapped employer company. |
| ACT-08 | Consultant | Person | ROL-08 | Request sourcing access on consultant-open job requirements and submit candidate shortlists. | STATED | Section 2, p. 2; Section 3, p. 2 | Restricted to consultant-open requirements. |
| ACT-09 | Placement Officer (TPO) | Person | ROL-09 | Facilitate campus and fresher hiring workflows for institutional candidates. | STATED | Section 2, p. 2; Section 3, p. 2 | Exact TPO workflow steps and privileges are NOT STATED (GAP-06). |
| ACT-10 | Payment Gateway | External system | NOT APPLICABLE | Process payment orders, wallet recharges, and refunds, returning transaction references and statuses. | STATED | Section 6, p. 5 | Owns card/bank processing. |
| ACT-11 | Identity Verification Service | External system | NOT APPLICABLE | Execute national identity verification checks and return verification outcome and token. | STATED | Section 6, p. 5 | Prevents clear-text ID storage. |
| ACT-12 | Company Registration and Tax Verification Service | External system | NOT APPLICABLE | Validate employer registration and tax identifiers and return verification status. | STATED | Section 6, p. 5 | Used during employer onboarding. |
| ACT-13 | Gig Fulfilment System | External system | NOT APPLICABLE | Run accepted gig fulfilment externally and return assignment status and reconciled earnings. | STATED | Section 2, p. 2; Section 6, p. 5 | Integration boundary for WF-11. |
| ACT-14 | Legacy Job and Candidate Systems | External system | NOT APPLICABLE | Supply historical jobs and candidate records for migration and periodic sync. | STATED | Section 1, p. 2; Section 6, p. 5 | Migration/ETL out of hackathon build scope; sync boundary in scope. |
| ACT-15 | Messaging and Notification Providers | External system | NOT APPLICABLE | Deliver email, SMS, and messaging-app notifications and return delivery status. | STATED | Section 6, p. 5 | Used in WF-05 and WF-09. |
| ACT-16 | Social Sharing Platforms | External system | NOT APPLICABLE | Receive outbound share links and track share events. | STATED | Section 6, p. 5 | Outbound links only. |
| ACT-17 | Mapping and Geolocation Service | External system | NOT APPLICABLE | Provide optional coordinates and place references for locations. | STATED | Section 6, p. 5 | Treated as optional. |
| ACT-18 | Company Review and Salary Data Provider | External system | NOT APPLICABLE | Provide optional reference company ratings and salary benchmarks with attribution and refresh date. | STATED | Section 6, p. 5 | Reference only (Tier 3). |
| ACT-19 | Job Alert and Notification Dispatch Job | Scheduled job | NOT APPLICABLE | Match newly published job requirements against candidate job alert preferences and trigger outbound notifications. | INFERRED | Section 2, p. 2; Section 4, p. 3 | Inferred automated process driving periodic job alerts in WF-09. |
| ACT-20 | Session Expiry and Data Retention Job | Scheduled job | NOT APPLICABLE | Expire inactive sessions to free licensed device slots and execute candidate retention/inactivity deletion rules. | INFERRED | Section 5 RG4 & RG9, p. 4 | RG4 explicitly cites scheduled process option for retention; RG9 requires expired sessions not to count against limits. |
| ACT-21 | Gig Earnings and Status Reconciliation Job | Scheduled job | NOT APPLICABLE | Periodically reconcile gig assignment statuses and estimated/total/projected earnings from ACT-13. | INFERRED | Section 2, p. 2; Section 6, p. 5 | Inferred reconciliation worker for external gig fulfilment boundary in WF-11. |

#### Roles (F2.4)

| ID | Role | Status | Source | Note |
| --- | --- | --- | --- | --- |
| ROL-01 | Super Admin | STATED | Section 3, p. 2 | Full platform governance and audit visibility. |
| ROL-02 | Admin | STATED | Section 3, p. 2 | Platform operations, verification oversight, master data, support, and FAQs. |
| ROL-03 | Account Admin | STATED | Section 3, p. 2 | Employer account administration, licences, seats, and recruiter mapping. |
| ROL-04 | Guest | STATED | Section 3, p. 2 | Unauthenticated read-only browsing and registration entry. |
| ROL-05 | Candidate | STATED | Section 3, p. 2 | Candidate and gig worker self-service access. |
| ROL-06 | Employer | STATED | Section 3, p. 2 | Hiring organisation and gig requester access; internal employer sub-roles are explicitly out of scope. |
| ROL-07 | Recruiter | STATED | Section 3, p. 2 | Own-company scoped sourcing, outreach, and pipeline access; cannot register candidates. |
| ROL-08 | Consultant | STATED | Section 3, p. 2 | Consultant-open job sourcing request and shortlist access. |
| ROL-09 | Placement Officer (TPO) | STATED | Section 3, p. 2 | Campus and fresher hiring role; detailed permissions NOT STATED (GAP-06). |

#### Permissions (F2.5)

| Role | Feature | Permission | Source |
| --- | --- | --- | --- |
| ROL-01 | FEA-01 | View, Create, Edit, Delete | Section 3, p. 2; Section 4, p. 3 |
| ROL-01 | FEA-04 | View, Edit | Section 3, p. 2; Section 5 RG9, p. 4 |
| ROL-01 | FEA-09 | View, Approve | Section 3, p. 2; Section 4, p. 3 |
| ROL-01 | FEA-17 | View, Create, Edit, Approve | Section 3, p. 2; Section 4, p. 3 |
| ROL-01 | FEA-26 | View | Section 3, p. 2; Section 5 RG4, p. 4 |
| ROL-02 | FEA-01 | View, Create, Edit | Section 3, p. 2; Section 4, p. 3 |
| ROL-02 | FEA-09 | View, Approve | Section 3, p. 2; Section 4, p. 3 |
| ROL-02 | FEA-21 | View, Create, Edit | Section 2, p. 2; Section 3, p. 2 |
| ROL-02 | FEA-26 | View | Section 3, p. 2; Section 4, p. 3 |
| ROL-03 | FEA-04 | View, Edit | Section 3, p. 2; Section 5 RG9, p. 4 |
| ROL-03 | FEA-09 | View, Create, Edit | Section 3, p. 2; Section 4, p. 3 |
| ROL-03 | FEA-10 | View, Create, Edit, Delete | Section 3, p. 2; Section 4, p. 3 |
| ROL-03 | FEA-17 | View, Create, Edit | Section 3, p. 2; Section 4, p. 3 |
| ROL-03 | FEA-18 | View, Create | Section 2, p. 2; Section 4, p. 3 |
| ROL-03 | FEA-19 | View | Section 4, p. 3; Section 5 RG10, p. 4 |
| ROL-04 | FEA-02 | Create | Section 2, p. 2; Section 3, p. 2 |
| ROL-04 | FEA-07 | View | Section 2, p. 2; Section 3, p. 2 |
| ROL-04 | FEA-21 | View | Section 2, p. 2; Section 3, p. 2 |
| ROL-05 | FEA-02 | Create | Section 2, p. 2; Section 3, p. 2 |
| ROL-05 | FEA-03 | View, Create | Section 2, p. 2; Section 5 RG9, p. 4 |
| ROL-05 | FEA-04 | View, Edit | Section 5 RG9, p. 4 |
| ROL-05 | FEA-05 | View, Create, Edit | Section 2, p. 2; Section 4, p. 3 |
| ROL-05 | FEA-06 | View, Create, Edit, Delete | Section 2, p. 2; Section 4, p. 3 |
| ROL-05 | FEA-07 | View, Create | Section 2, p. 2; Section 4, p. 3 |
| ROL-05 | FEA-08 | View | Section 2, p. 2; Section 4, p. 3 |
| ROL-05 | FEA-16 | View, Create, Delete | Section 2, p. 2; Section 3, p. 2 |
| ROL-05 | FEA-20 | View, Edit | Section 2, p. 2; Section 4, p. 3 |
| ROL-05 | FEA-21 | View, Create | Section 2, p. 2; Section 4, p. 3 |
| ROL-05 | FEA-22 | View, Create, Edit | Section 2, p. 2; Section 4, p. 3 |
| ROL-05 | FEA-23 | View, Create | Section 2, p. 2; Section 4, p. 3 |
| ROL-05 | FEA-24 | View | Section 2, p. 2; Section 6, p. 5 |
| ROL-06 | FEA-03 | View, Create | Section 4, p. 3; Section 5 RG9, p. 4 |
| ROL-06 | FEA-08 | View, Edit | Section 2, p. 2; Section 4, p. 3 |
| ROL-06 | FEA-09 | View, Create, Edit | Section 2, p. 2; Section 4, p. 3 |
| ROL-06 | FEA-11 | View, Create, Edit | Section 2, p. 2; Section 4, p. 3 |
| ROL-06 | FEA-12 | View, Create, Edit, Delete | Section 2, p. 2; Section 7, p. 6 |
| ROL-06 | FEA-13 | View, Create | Section 2, p. 2; Section 4, p. 3 |
| ROL-06 | FEA-14 | View, Create | Section 2, p. 2; Section 7 B37, p. 9 |
| ROL-06 | FEA-15 | View, Approve | Section 2, p. 2; Section 4, p. 3 |
| ROL-06 | FEA-16 | View, Create, Delete | Section 2, p. 2; Section 4, p. 3 |
| ROL-06 | FEA-18 | View, Create | Section 2, p. 2; Section 4, p. 3 |
| ROL-06 | FEA-19 | View, Create | Section 2, p. 2; Section 5 RG10, p. 4 |
| ROL-06 | FEA-20 | View, Edit | Section 2, p. 2; Section 4, p. 3 |
| ROL-06 | FEA-21 | View, Create | Section 2, p. 2; Section 4, p. 3 |
| ROL-06 | FEA-23 | View, Create, Edit, Approve | Section 2, p. 2; Section 4, p. 3 |
| ROL-06 | FEA-24 | View, Create | Section 2, p. 2; Section 6, p. 5 |
| ROL-06 | FEA-25 | View, Create, Delete | Section 2, p. 2; Section 4, p. 3 |
| ROL-07 | FEA-03 | View, Create | Section 4, p. 3; Section 5 RG9, p. 4 |
| ROL-07 | FEA-08 | View, Edit | Section 2, p. 2; Section 3, p. 2 |
| ROL-07 | FEA-11 | View, Edit | Section 3, p. 2; Section 4, p. 3 |
| ROL-07 | FEA-12 | View, Create, Edit | Section 2, p. 2; Section 3, p. 2 |
| ROL-07 | FEA-13 | View, Create | Section 2, p. 2; Section 3, p. 2 |
| ROL-07 | FEA-14 | View, Create | Section 2, p. 2; Section 7 B37, p. 9 |
| ROL-07 | FEA-19 | View, Create | Section 2, p. 2; Section 5 RG10, p. 4 |
| ROL-07 | FEA-20 | View, Edit | Section 2, p. 2; Section 4, p. 3 |
| ROL-07 | FEA-21 | View, Create | Section 2, p. 2; Section 4, p. 3 |
| ROL-08 | FEA-03 | View, Create | Section 4, p. 3; Section 5 RG9, p. 4 |
| ROL-08 | FEA-11 | View | Section 3, p. 2; Section 4, p. 3 |
| ROL-08 | FEA-13 | View, Create | Section 2, p. 2; Section 3, p. 2 |
| ROL-08 | FEA-15 | View, Create | Section 2, p. 2; Section 3, p. 2 |
| ROL-08 | FEA-20 | View, Edit | Section 2, p. 2; Section 4, p. 3 |
| ROL-08 | FEA-21 | View, Create | Section 2, p. 2; Section 4, p. 3 |
| ROL-09 | FEA-07 | View | Section 2, p. 2; Section 3, p. 2 |
| ROL-09 | FEA-08 | View | Section 2, p. 2; Section 3, p. 2 |

### 3.3 Workflows (F3)

#### Workflows (F3.1, F3.2, F3.6)

| ID | Workflow | Trigger | End state | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01 | Candidate Registration, Login, Profile Building, Resume Creation, and Self-Assessment | Guest initiates candidate registration on Talentra. | Candidate has an active verified account, populated profile with completion score, versioned resume, and recorded self-assessment score. | STATED | Section 2, p. 2 | Core Workflow 1. Resume and assessment domains are Tier 2 in Section 4 (GAP-05). |
| WF-02 | Job Search, Application, and Application Status Tracking | Candidate searches published job requirements. | Job application is submitted and tracked through pipeline stages to terminal state (`joined` or `rejected`). | STATED | Section 2, p. 2; Section 4, p. 3 | Core Workflow 2. |
| WF-03 | Employer and Client Registration, Verification, and Job Requirement Posting | Employer or Account Admin initiates organisation registration. | Organisation is verified, recruiters are mapped, and a validated job requirement is published with consultant-openness configured. | STATED | Section 2, p. 2; Section 4, p. 3; Section 6, p. 5 | Core Workflow 3. |
| WF-04 | Questionnaire Creation Attached to Job Requirements | Employer or mapped Recruiter creates a screening questionnaire for a job requirement. | Screening questionnaire is saved and attached to the target job requirement for candidate applications. | STATED | Section 2, p. 2; Section 7, p. 6 | Core Workflow 4. |
| WF-05 | Candidate Sourcing by Employers and Recruiters, Including Bulk Outreach | Employer or mapped Recruiter searches candidate profiles for an active job requirement. | Non-blocked candidates are viewed, shortlisted, downloaded (with credit deduction), and contacted via bulk outreach with delivery tracked. | STATED | Section 2, p. 2; Section 4, p. 3; Section 7 B37, p. 9 | Core Workflow 5. |
| WF-06 | Consultant Request to Source for a Job and Employer Acceptance or Decline | Consultant discovers a consultant-open job requirement and submits a sourcing request. | Sourcing request is accepted (enabling consultant candidate shortlisting) or declined by the owning employer. | STATED | Section 2, p. 2; Section 3, p. 2; Section 4, p. 3 | Core Workflow 6. |
| WF-07 | Blocking of Users and Companies | Candidate (or authorized user) submits a block against an employer, recruiter, consultant, or user. | Blocking entry is active and the blocked party is completely prevented from viewing or contacting the blocker at the database/access layer. | CONFLICTING | Section 2, p. 2; Section 3, p. 2; Section 4, p. 3 | Core Workflow 7 & mandatory Section 3 rule, but placed in Tier 2 Expected in Section 4 (GAP-05). |
| WF-08 | Wallet Recharge and Credit Consumption for Postings, Profile Downloads, and Outreach | Employer or Account Admin initiates wallet recharge or triggers a billable action (posting, download, outreach). | Payment order is settled via Payment Gateway and append-only wallet ledger reflects credit addition or deduction and invoice/refund state. | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG10, p. 4; Section 6, p. 5 | Core Workflow 8. |
| WF-09 | Notifications and Job Alerts | User updates notification/alert preferences or a platform event (new matching job, pipeline update, outreach) occurs. | Notification is dispatched via external provider respecting user preferences and delivery status is recorded. | STATED | Section 2, p. 2; Section 4, p. 3; Section 6, p. 5 | Core Workflow 9. |
| WF-10 | Support Tickets and FAQs | User browses FAQs or submits a support ticket. | User resolves question via FAQ or Admin resolves and closes the support ticket. | CONFLICTING | Section 2, p. 2; Section 4, p. 3 | Core Workflow 10 in Section 2 vs Tier 2 Expected in Section 4 (GAP-05). |
| WF-11 | Gig Marketplace End-to-End Lifecycle | Employer posts a gig request and gig worker maintains a separate gig profile and applies. | Accepted gig is handed off to external fulfilment system, status and earnings are reconciled, and requester rates the completed gig. | STATED | Section 2, p. 2; Section 4, p. 3; Section 6, p. 5; Section 7 B35, p. 8 | Primary revenue category lifecycle. |
| WF-12 | Licensed Device and Session Login, Concurrency Limit Enforcement, and Revocation | Licensed user submits login credentials from a device or requests revocation of an active session/device. | Active session is granted within licence device limits or rejected and audited; revoked/expired sessions release device slots. | STATED | Section 4, p. 3; Section 5 RG2 & RG9, p. 4; Section 7 B45, p. 9 | Mandatory database-level licensing and concurrency workflow. |

#### Steps (F3.3, F3.4, F3.5)

| Step | Action | Actor | Feature | Decision | Exception | Source |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01.1 | Submit candidate registration with lowercase email, E.164 phone with country code, password, and explicit consent. | ACT-04 | FEA-02 | If initiator holds Recruiter role -> reject proxy registration (BR-05); else -> validate unique email and create account + consent record. | Duplicate email violates `uq_user_email` constraint; recruiter proxy registration rejected at DB/access layer and audited (FEA-26). | Section 2, p. 2; Section 3, p. 2; Section 5 RG3, p. 4 |
| WF-01.2 | Optionally invoke external national identity verification and store verification outcome and token. | ACT-11 | FEA-02 | If identity check succeeds -> store verified outcome + token; if check fails -> store failed outcome. | External service outage/retry/idempotency path is NOT STATED (GAP-08); raw national ID is never stored in clear text (BR-15). | Section 6, p. 5 |
| WF-01.3 | Authenticate candidate account and establish session under device/session controls (executes WF-12). | ACT-05 | FEA-03 | If credentials valid and within session limits -> create active session and log candidate login activity; else -> reject login and audit. | Invalid credentials or session limit breach rejected and logged to append-only audit trail (FEA-26). | Section 2, p. 2; Section 4, p. 3; Section 5 RG9, p. 4 |
| WF-01.4 | Enter and save candidate profile core details (personal, contact, education, work experience, skills, languages, profile projects) and recalculate completion score. | ACT-05 | FEA-05 | If mandatory fields and lookup references valid -> persist UTF-8 profile, update completion score, and log activity; else -> return validation error. | Invalid master-data lookup key rejected by FK constraint; invalid date range rejected by check constraint (`end >= start`). | Section 2, p. 2; Section 4, p. 3; Section 5 RG2 & RG3, p. 4 |
| WF-01.5 | Create and save a versioned resume using a selected template. | ACT-05 | FEA-06 | If template active -> create new resume version record; else -> reject inactive template. | Inactive or missing template rejected by FK/status validation; resume versioning priority conflict logged in GAP-05. | Section 2, p. 2; Section 4, p. 3 |
| WF-01.6 | Complete a self-assessment and persist the resulting assessment score on the candidate profile. | ACT-05 | FEA-06 | If assessment submitted -> record score and update profile; else -> keep assessment incomplete. | Scoring rubric and retake policy are NOT STATED; assessment domain Tier 2 conflict logged in GAP-05. | Section 2, p. 2; Section 4, p. 3 |
| WF-02.1 | Search published job requirements using master-data filters (category, location, skills, work type) and record candidate search history. | ACT-05 | FEA-07 | If published jobs match criteria -> display results and log search history; else -> return empty result set. | Unpublished or soft-deleted job requirements excluded by default query filter; high-volume search latency target NOT STATED (GAP-19). | Section 2, p. 2; Section 4, p. 3; Section 5 RG4, p. 4 |
| WF-02.2 | Select a published job requirement, complete any attached screening questionnaire, and submit application. | ACT-05 | FEA-07 | If questionnaire attached -> require questionnaire answers before submission; else -> submit application directly in `applied` stage. | Duplicate application for same job/candidate rejected by unique constraint; auto-knockout screening rules NOT STATED (GAP-15). | Section 2, p. 2; Section 4, p. 3 |
| WF-02.3 | Review incoming application within company-scoped pipeline and advance status (`shortlisted`, `interviewed`, `offered`, `joined`, or `rejected`). | ACT-07 | FEA-08 | If Recruiter is mapped to owning company (BR-02) -> update pipeline stage; else -> deny access. | Unmapped recruiter access rejected at DB/access layer; invalid stage code rejected by lookup FK; allowed stage-skipping/reversion rules NOT STATED (GAP-14). | Section 3, p. 2; Section 4, p. 3; Section 7 B34, p. 8 |
| WF-02.4 | Trigger candidate notification upon application stage change (handoff to WF-09). | ACT-15 | FEA-20 | If candidate notification preference enabled -> dispatch status update via preferred channel; else -> suppress outbound message. | External messaging provider outage/retry behaviour NOT STATED (GAP-10). | Section 2, p. 2; Section 6, p. 5 |
| WF-02.5 | View current application status and full application history. | ACT-05 | FEA-08 | If application belongs to authenticated candidate -> display current pipeline stage; else -> deny access. | Cross-candidate data access blocked by DB/access-layer privilege rule (BR-01). | Section 2, p. 2; Section 3, p. 2 |
| WF-03.1 | Register employer or client organisation with company details, locations, hierarchy, account administrator, and country/type-coded tax and registration identifiers. | ACT-06 | FEA-09 | If required identifiers and master-data locations valid -> create organisation in `pending_verification` status; else -> reject submission. | Missing country/type code or invalid location FK rejected by DB constraints; optional geolocation lookup via ACT-17 skipped if unavailable. | Section 2, p. 2; Section 4, p. 3; Section 5 RG3, p. 4; Section 6, p. 5 |
| WF-03.2 | Submit company registration and tax identifiers to external verification service and record verification status. | ACT-12 | FEA-09 | If external verification passes -> mark organisation `verified`; if fails -> mark verification failed and notify Account Admin. | External verification service outage/idempotency/retry behaviour NOT STATED (GAP-08). | Section 2, p. 2; Section 6, p. 5 |
| WF-03.3 | Review and approve organisation verification status if manual administrative sign-off is required. | ACT-02 | FEA-09 | If organisation approved -> activate employer account and audit approval; if rejected -> hold account. | Unverified organisation prevented from posting live requirements; audit record written to FEA-26. | Section 3, p. 2; Section 4, p. 3 |
| WF-03.4 | Map internal recruiters to the verified employer organisation with effective start/end dates and allocate licensed seats. | ACT-03 | FEA-10 | If organisation has available licence seats -> create effective-dated recruiter mapping and seat allocation; else -> reject allocation. | Exceeding licence max users rejected by DB constraint/transactional lock (BR-11); invalid effective date range rejected by check constraint. | Section 4, p. 3; Section 5 RG2 & RG9, p. 4; Section 7 B34, p. 8 |
| WF-03.5 | Create and publish a job requirement specifying job category, positions, salary range, requirements, and `is_open_to_consultants` boolean flag (deducting posting credits via WF-08). | ACT-06 | FEA-11 | If salary/date constraints pass and sufficient wallet credits exist -> publish job requirement and record credit deduction; else -> save as draft or reject. | `min_salary > max_salary` rejected by check constraint; insufficient wallet credits rejected by WF-08 (exact credit tariff NOT STATED, GAP-13). | Section 2, p. 2; Section 4, p. 3; Section 5 RG2 & RG3, p. 4 |
| WF-04.1 | Author screening questions and response structure for a job requirement. | ACT-06 | FEA-12 | If actor owns organisation or is mapped recruiter for that company (BR-02) -> create questionnaire draft; else -> deny access. | Cross-company recruiter creation blocked at DB/access layer (BR-01, BR-02). | Section 2, p. 2; Section 3, p. 2 |
| WF-04.2 | Attach the screening questionnaire to the target job requirement. | ACT-06 | FEA-12 | If target job requirement belongs to actor's organisation -> link questionnaire to job requirement; else -> reject link. | Missing or cross-company `job_requirement_id` rejected by FK and own-company access rule. | Section 2, p. 2; Section 7, p. 6 |
| WF-04.3 | Present attached questionnaire to candidates when they initiate WF-02.2 application. | ACT-05 | FEA-07 | If job requirement has an active questionnaire -> capture candidate answers on application submission; else -> proceed without questionnaire. | Incomplete mandatory responses rejected prior to application creation; knockout scoring rules NOT STATED (GAP-15). | Section 2, p. 2; Section 7, p. 6 |
| WF-05.1 | Search candidate profiles for an own-company job requirement, applying database/access-layer blocking exclusion. | ACT-07 | FEA-13 | If recruiter is mapped to job's company (BR-02) -> return matching candidates who have NOT blocked the recruiter or employer (BR-04); else -> deny access. | Blocked candidates are excluded at DB/access layer; unmapped recruiter query denied. | Section 2, p. 2; Section 3, p. 2; Section 7 B59, p. 10 |
| WF-05.2 | View a candidate profile and append an immutable profile view history record. | ACT-07 | FEA-13 | If candidate has not blocked actor/employer -> display profile and append view record (actor, candidate, UTC timestamp); else -> deny access. | View history table rejects UPDATE/DELETE (BR-12); blocked candidate returns not found/access denied. | Section 4, p. 3; Section 5 RG10, p. 4 |
| WF-05.3 | Download candidate profile/resume, deduct credits via WF-08, and append an immutable profile download history record. | ACT-07 | FEA-13 | If wallet has sufficient credits and candidate is not blocked -> append credit deduction ledger entry and download history record; else -> block download. | Insufficient credits block download (exact credit cost NOT STATED, GAP-13); download history is append-only (BR-12). | Section 2, p. 2; Section 4, p. 3; Section 5 RG10, p. 4 |
| WF-05.4 | Shortlist or bookmark selected candidates against the job requirement. | ACT-07 | FEA-13 | If candidate is not blocked and job belongs to recruiter's company -> add to shortlist/bookmark history; else -> reject. | Duplicate shortlist entry prevented by unique constraint; cross-company access rejected. | Section 2, p. 2; Section 4, p. 3 |
| WF-05.5 | Create a bulk outreach batch targeting selected non-blocked candidates and consume outreach credits via WF-08. | ACT-07 | FEA-14 | If sufficient credits exist -> filter out any blocked candidates, create outreach batch + recipient rows, and append credit deduction; else -> reject batch. | Blocked recipients stripped/rejected at DB/access layer (BR-04); insufficient credits halt batch creation (GAP-13). | Section 2, p. 2; Section 7 B37, p. 9 |
| WF-05.6 | Dispatch bulk outreach messages through external messaging providers and record per-recipient delivery status. | ACT-15 | FEA-20 | If provider accepts message -> update recipient delivery status; if delivery fails -> mark recipient failed. | External messaging provider outage, retry, and credit-refund behaviour on failed delivery are NOT STATED (GAP-10). | Section 6, p. 5; Section 7 B37, p. 9 |
| WF-06.1 | Browse job requirements filtered strictly to those flagged `is_open_to_consultants = true`. | ACT-08 | FEA-11 | If `is_open_to_consultants = true` -> display requirement to consultant; else -> hide requirement (BR-03). | Non-open job requirements are inaccessible to consultant role at DB/access layer. | Section 2, p. 2; Section 3, p. 2; Section 7 B46, p. 9 |
| WF-06.2 | Submit a consultant sourcing request for a consultant-open job requirement. | ACT-08 | FEA-15 | If requirement is open to consultants and no active duplicate request exists -> create sourcing request in `requested` status; else -> reject. | DB constraint/access rule rejects request if `is_open_to_consultants = false` (BR-03). | Section 2, p. 2; Section 4, p. 3; Section 7 B46, p. 9 |
| WF-06.3 | Review incoming consultant sourcing request and accept or decline it. | ACT-06 | FEA-15 | If employer accepts -> set status to `accepted` and grant consultant sourcing access to that requirement; if declined -> set status to `declined`. | Only owning employer can decide; decision is recorded with actor and UTC timestamp. | Section 2, p. 2; Section 4, p. 3 |
| WF-06.4 | Notify consultant of acceptance or decline via WF-09. | ACT-15 | FEA-20 | If notification preference enabled -> send decision notification; else -> record in-app status only. | External notification provider failure path NOT STATED (GAP-10). | Section 2, p. 2; Section 6, p. 5 |
| WF-06.5 | Upon acceptance, source non-blocked candidates and submit a candidate shortlist referencing the Jobs and Applications shortlist. | ACT-08 | FEA-13 | If sourcing request is `accepted` and candidate has not blocked consultant (BR-04) -> add candidate to sourcing shortlist; else -> reject. | Consultant cannot register a new candidate or view candidates who blocked them (BR-04). | Section 2, p. 2; Section 3, p. 2; Section 7, p. 6 |
| WF-07.1 | Select target employer, recruiter, consultant, or user to block and submit block request. | ACT-05 | FEA-16 | If target entity exists and is not already blocked -> insert active blocking entry and write audit record; else -> return existing block status. | Duplicate active block prevented by unique constraint; Tier 2 placement conflict logged in GAP-05. | Section 2, p. 2; Section 3, p. 2; Section 7 B59, p. 10 |
| WF-07.2 | Enforce blocking invisibility across all candidate search, profile view, download, shortlisting, and bulk outreach queries. | ACT-07 | FEA-16 | If an active block exists between candidate and requesting actor or actor's organisation -> suppress candidate from all query results (BR-04); else -> allow normal access. | Enforced at DB/access layer; unblocking and mutual employer-blocking rules are NOT STATED (GAP-27). | Section 3, p. 2; Section 7 B59, p. 10 |
| WF-07.3 | Record blocking creation or removal event in the append-only audit trail. | ACT-05 | FEA-26 | If block state changes -> append immutable audit record with blocker, blocked party, and UTC timestamp; else -> no audit entry. | Audit table denies UPDATE/DELETE (BR-06). | Section 3, p. 2; Section 5 RG4, p. 4 |
| WF-08.1 | Initiate wallet recharge or subscription payment order specifying fixed-precision amount and currency code. | ACT-03 | FEA-18 | If amount > 0 and currency code valid -> create payment order in `initiated` status and hand off to Payment Gateway; else -> reject. | Non-positive amount or invalid currency lookup rejected by DB constraints (BR-14). | Section 2, p. 2; Section 4, p. 3; Section 5 RG3, p. 4 |
| WF-08.2 | Process payment externally and return transaction reference and payment status to Talentra. | ACT-10 | FEA-18 | If gateway confirms success -> update payment order to `succeeded` and generate invoice; if failed -> mark `failed`. | External payment gateway timeout, webhook retry, and idempotency key policy are NOT STATED (GAP-07); raw card/bank data is never stored (BR-15). | Section 6, p. 5 |
| WF-08.3 | Credit the organisation wallet by inserting an append-only ledger entry referencing the succeeded payment order. | ACT-03 | FEA-19 | If payment order status is `succeeded` -> append positive credit ledger entry; else -> do not credit wallet. | Wallet ledger is strictly append-only; in-place balance updates are prohibited (BR-12). | Section 4, p. 3; Section 5 RG10, p. 4 |
| WF-08.4 | Consume wallet credits when an employer or recruiter posts a job, downloads a candidate profile, or executes bulk outreach. | ACT-07 | FEA-19 | If calculated available wallet balance >= required credits -> append negative credit ledger entry linked to the billable event; else -> reject billable action. | Concurrent credit deductions must prevent negative balance; exact credit prices per action are NOT STATED (GAP-13). | Section 2, p. 2; Section 4, p. 3; Section 5 RG10, p. 4 |
| WF-08.5 | Process a payment refund or ledger correction by appending a new offsetting ledger entry referencing the original entry. | ACT-10 | FEA-19 | If refund/correction approved -> append offsetting ledger entry referencing original entry ID and record refund status; else -> retain original ledger unchanged. | Direct UPDATE/DELETE on payment or wallet ledger rejected at DB layer (BR-12). | Section 4, p. 3; Section 5 RG10, p. 4 |
| WF-09.1 | Configure notification channels, job alert criteria, preferred UI language, and privacy settings. | ACT-05 | FEA-20 | If lookup codes (channel, language) valid -> persist user preferences; else -> reject invalid code. | Invalid language or channel code rejected by master-data FK constraint. | Section 2, p. 2; Section 4, p. 3 |
| WF-09.2 | Match newly published job requirements against candidate job alert preferences or capture transactional workflow triggers. | ACT-19 | FEA-20 | If user preferences permit notification for event -> queue notification delivery record in user's preferred language; else -> skip dispatch. | Missing translation key falls back to default language (FR-01); exact supported language list NOT STATED (GAP-24). | Section 2, p. 2; Section 4, p. 3; Section 5 RG7, p. 4 |
| WF-09.3 | Dispatch queued notifications via external email, SMS, or messaging-app providers. | ACT-15 | FEA-20 | If provider accepts dispatch -> store external provider reference and delivery status; if rejected -> record failed delivery status. | External provider outage, backoff, and message-body audit retention window are NOT STATED (GAP-10). | Section 6, p. 5; Section 7 B57, p. 10 |
| WF-10.1 | Browse published FAQs filtered by user UI language before opening a ticket. | ACT-05 | FEA-21 | If FAQ answers user's question -> end workflow without ticket; else -> proceed to ticket submission. | Missing FAQ translation falls back to default language; Tier 2 placement conflict logged in GAP-05. | Section 2, p. 2; Section 4, p. 3 |
| WF-10.2 | Submit a support ticket with issue details and category. | ACT-05 | FEA-21 | If required fields provided -> create ticket in `open` status; else -> return validation error. | Support ticket SLA and mandatory field set are NOT STATED (GAP-26). | Section 2, p. 2; Section 4, p. 3 |
| WF-10.3 | Review, respond to, resolve, and close the support ticket (or publish/update FAQs). | ACT-02 | FEA-21 | If issue resolved -> update ticket status to `resolved`/`closed` and trigger notification (WF-09); else -> keep `in_progress`. | Escalation workflow and FAQ approval rules are NOT STATED (GAP-26). | Section 2, p. 2; Section 3, p. 2 |
| WF-11.1 | Create and maintain a separate gig worker profile with availability windows, service offerings, and fixed or rate-based charge rates. | ACT-05 | FEA-22 | If worker has active candidate/user account -> create/update separate gig worker profile with decimal charge rate and currency code; else -> require registration (WF-01). | Invalid availability window (`end < start`) rejected by DB check constraint (BR-14). | Section 2, p. 2; Section 4, p. 3 |
| WF-11.2 | Post a short-duration project-based gig request with start/end window and fixed or rate-based price. | ACT-06 | FEA-23 | If `end_at >= start_at` and price valid -> publish gig request in `open` status; else -> reject invalid window or price. | Invalid date window or missing currency code rejected by DB check constraints (BR-14); shared vs separate gig schema decision logged in GAP-12. | Section 2, p. 2; Section 4, p. 3; Section 5 RG2 & RG3, p. 4 |
| WF-11.3 | Submit a one-way gig application from gig worker to open gig request. | ACT-05 | FEA-23 | If gig request is `open` and gig worker has active gig profile -> create gig application in `applied` status; else -> reject application. | Bidirectional bidding from requester to worker is disallowed (BR-07). | Section 2, p. 2; Section 4, p. 3 |
| WF-11.4 | Review gig applications against requester's favourite/blacklist lists and accept or reject an application. | ACT-06 | FEA-23 | If worker is NOT blacklisted by requester (FEA-25) and gig window does NOT overlap any existing accepted gig for that worker (BR-09) -> accept application and create assignment; else -> reject or block selection. | Overlapping gig window for same gig worker is rejected at DB layer (BR-09, Section 7 B35); blacklisted worker excluded. | Section 2, p. 2; Section 4, p. 3; Section 7 B35, p. 8 |
| WF-11.5 | Hand off accepted gig assignment to the external gig fulfilment system and store the handoff reference. | ACT-13 | FEA-24 | If external fulfilment system accepts handoff -> persist external handoff reference and mark `handed_off`; else -> handle handoff failure. | External fulfilment system outage, retry, and idempotency rules are NOT STATED (GAP-09); Talentra does not run fulfilment (BR-10). | Section 2, p. 2; Section 6, p. 5 |
| WF-11.6 | Reconcile gig assignment status and earnings figures (estimated, total, projected) from the external gig fulfilment system. | ACT-21 | FEA-24 | If external status/earnings payload received -> update assignment status and decimal earnings reference fields; else -> retain last reconciled state. | Reconciliation schedule, conflict resolution, and dispute/cancellation handling are NOT STATED (GAP-09, GAP-28). | Section 2, p. 2; Section 6, p. 5 |
| WF-11.7 | Rate the gig worker upon gig completion and optionally update requester's favourite or blacklist entries. | ACT-06 | FEA-24 | If assignment status is `completed` -> record gig rating and optional favourite/blacklist update (FEA-25); else -> reject premature rating. | Rating scale bounds and post-completion rating window are NOT STATED (GAP-28). | Section 2, p. 2; Section 4, p. 3 |
| WF-12.1 | Submit login credentials along with device identifier for an account associated with a subscription licence. | ACT-07 | FEA-03 | If credentials valid and user account active -> proceed to concurrent session limit check; else -> reject login and log audit event. | Invalid credentials rejected and audited; password verified against stored hash (NFR-SEC-01). | Section 4, p. 3; Section 5 RG9, p. 4; Section 7 B78, p. 11 |
| WF-12.2 | Acquire transactional lock and count active (non-expired, non-revoked) sessions for the user against the licence's `max_devices_per_user`. | ACT-07 | FEA-03 | If active session count < `max_devices_per_user` -> register device (if new) and create active session with `started_at` and `last_activity_at`; else -> reject login. | Concurrent logins exceeding device cap are blocked by DB constraint or transactional lock (BR-11); force-evict vs strict-reject policy is NOT STATED (GAP-16). | Section 5 RG2 & RG9, p. 4; Section 7 B45, p. 9 |
| WF-12.3 | Record any rejected device-limit breach attempt in the append-only audit trail. | ACT-07 | FEA-26 | If login rejected due to device limit -> append immutable audit entry with user ID, device identifier, licence ID, and UTC timestamp; else -> no breach entry. | Audit insert cannot be bypassed or modified by application users (BR-06). | Section 5 RG9, p. 4 |
| WF-12.4 | Revoke a registered device or active session (by user, Account Admin, or Super Admin) and audit the revocation. | ACT-03 | FEA-04 | If target session is active -> stamp `ended_at`, mark session `revoked`, release device slot, and append audit entry; else -> return already closed. | Unauthorized revocation blocked by DB/access-layer role check; revocation audit record is append-only (BR-06). | Section 5 RG9, p. 4; Section 7 B36, p. 9 |
| WF-12.5 | Expire inactive sessions on schedule so expired sessions no longer count against the licensed device limit. | ACT-20 | FEA-03 | If `last_activity_at` exceeds idle timeout -> stamp `ended_at` and mark session `expired`; else -> keep session active. | Exact session idle timeout duration is NOT STATED (GAP-16). | Section 5 RG9, p. 4 |

### 3.4 Business requirements and rules (F4)

#### Business requirements (F4.1, F4.2)

| ID | Business requirement | Success measure | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| BRQ-01 | Unify fragmented legacy job requirements, candidate profiles, and applications into a single operational and analytical hiring pipeline view. | 10,000,000 candidate profiles, 1,000,000 job requirements, and 100,000,000 applications full-scale target (1,000,000 profiles, 100,000 jobs, and 5,000,000 applications laptop seed). | STATED | Section 1, p. 2; Section 6, p. 5 | Primary platform consolidation goal. |
| BRQ-02 | Improve candidate retention across hiring channels. | NOT STATED (no numeric retention percentage target provided in Docket). | STATED | Section 1, p. 2 | Missing numeric measure logged in GAP-17. |
| BRQ-03 | Support gig and project-based work as the primary revenue category alongside seven additional hiring and staffing categories. | 8 hiring categories in scope (gig as primary revenue category); numeric revenue target NOT STATED. | STATED | Section 2, p. 2 | Missing revenue measure logged in GAP-17. |
| BRQ-04 | Monetise employer and recruiter platform usage via subscriptions, licences, wallet recharges, and credit consumption. | 100% append-only ledger integrity and positive-integer licence enforcement; numeric revenue target NOT STATED. | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG9 & RG10, p. 4 | Missing revenue measure logged in GAP-17. |
| BRQ-05 | Exceed candidate and employer profile data coverage of major competitor job platforms in domains that matter to Talentra. | Benchmarked against at least 3 competitors (Naukri, Monster, LinkedIn). | STATED | Section 4, p. 3 | Competitive coverage benchmark. |
| BRQ-06 | Enforce database-level data standards, privilege isolation, sensitive data protection, and multilingual UI support across all modules. | 100% compliance across 10 mandatory rule groups (or formally justified deviations). | STATED | Section 3, p. 2; Section 5, p. 4 | Assessed via Section 5 compliance check. |

#### Business rules (F4.3 to F4.6)

| ID | Business rule | Condition | Outcome | Rule exception | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BR-01 | Database or access-layer privilege enforcement | Any actor executes a privileged read or write operation | Privilege check must be enforced in the database or access layer, never only in the UI | NONE | STATED | Section 3, p. 2 | Verified in Section 7 B79. |
| BR-02 | Recruiter own-company job scope | A recruiter views, edits, or sources for a job requirement | Recruiter may only see and act on job requirements assigned to their own effectively-mapped company | NONE | STATED | Section 3, p. 2; Section 7 B34, p. 8 | Enforced via effective-dated recruiter mapping. |
| BR-03 | Consultant-open requirement gate | A consultant browses or submits a sourcing request for a job requirement | Consultant may only work on job requirements flagged `is_open_to_consultants = true` | NONE | STATED | Section 3, p. 2; Section 7 B46, p. 9 | Controls WF-06. |
| BR-04 | Candidate blocking invisibility | A candidate has an active block against an employer, recruiter, or consultant | Blocked party must not see that candidate in search, profile view, download, shortlisting, or outreach | NONE | STATED | Section 3, p. 2; Section 7 B59, p. 10 | Controls WF-05, WF-06, WF-07. |
| BR-05 | No recruiter proxy registration | A recruiter attempts to register a candidate account | System rejects account creation; recruiters may only contact existing candidates | NONE | STATED | Section 3, p. 2 | Controls WF-01. |
| BR-06 | Immutable audit trail for sensitive actions | Any sensitive action, device-limit breach, or session revocation occurs | System appends an immutable audit record; application users cannot update or delete audit records | NONE | STATED | Section 3, p. 2; Section 5 RG4 & RG9, p. 4 | Cross-cutting rule. |
| BR-07 | Gig one-way bidding rule | A gig worker applies to a gig request | Bids flow only from gig worker to gig request; requester accepts or rejects; bidirectional bidding is prohibited | NONE | STATED | Section 2, p. 2 | Controls WF-11. |
| BR-08 | Separate gig worker profile | A candidate participates in the gig marketplace | Gig worker maintains a separate profile (availability, service offerings, charge rates) distinct from permanent/temporary profiles | NONE | STATED | Section 2, p. 2 | Controls WF-11. |
| BR-09 | Non-overlapping gig assignment windows | A requester accepts a gig application for a gig worker | Accepted gig start/end windows cannot overlap for the same gig worker, enforced at DB layer | NONE | STATED | Section 7 B35, p. 8 | Controls WF-11.4. |
| BR-10 | External gig fulfilment boundary | A gig application is accepted | Platform stores handoff reference and reconciles status and earnings (estimated, total, projected) from external system; platform does not execute fulfilment | NONE | STATED | Section 2, p. 2; Section 6, p. 5 | Controls WF-11.5–WF-11.6. |
| BR-11 | Licensed device and concurrent session limit | A user logs in under a subscription licence | Active sessions cannot exceed licence's positive-integer `max_devices_per_user`, enforced by DB constraints or transactional locking; excess attempt is rejected and audited | Expired or revoked sessions are not counted | STATED | Section 5 RG2 & RG9, p. 4; Section 7 B45, p. 9 | Controls WF-12. |
| BR-12 | Append-only financial and history ledgers | Any payment, wallet recharge, credit deduction, refund, correction, profile view, or profile download occurs | System appends a new record; corrections reference the original entry and never update in place | NONE | STATED | Section 5 RG10, p. 4 | Controls WF-05 and WF-08. |
| BR-13 | Non-overlapping subscription periods | A subscription period is created or renewed for a licence | Subscription start/end periods cannot overlap for the same licence, enforced by DB constraint or exclusion rule | NONE | STATED | Section 5 RG10, p. 4; Section 7 B47, p. 9 | Controls FEA-17. |
| BR-14 | Date range and monetary integrity | Any entity stores a start/end range or money value | Check constraint enforces `end >= start` and `min_salary <= max_salary`; money uses fixed-precision decimal with companion currency code | NONE | STATED | Section 5 RG2 & RG3, p. 4 | Applies across jobs, gigs, subscriptions, and payments. |
| BR-15 | External sensitive data non-storage | Payment gateway or national identity verification is used | Platform stores only references, status, and tokens; raw card/bank data and clear-text national identity numbers are never stored | NONE | STATED | Section 6, p. 5 | Controls WF-01 and WF-08. |
| BR-16 | No employer sub-roles in current version | Employer organisation assigns user privileges | Sub-roles inside an employer organisation (e.g., separate posting, interviewing, pipeline roles) are excluded from this version | Design must note how to extend later | STATED | Section 3, p. 2 | Explicit scope boundary. |

### 3.5 Data entities (F5)

#### Entities (F5.1, F5.2, F5.4, F5.5, F5.6)

| ID | Entity | Key attributes | Stages | Data source | Sensitivity | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ENT-01 | User Account | id, email, phone_e164, country_code, password_hash, status, created_at, deleted_at | registered -> active -> suspended -> deleted | User entry | Sensitive | STATED | Section 4, p. 3; Section 5 RG3 & RG6, p. 4 | Credentials classified Sensitive. |
| ENT-02 | Role and Permission | id, role_code, permission_code, feature_code, is_active | NONE | User entry | Internal | STATED | Section 3, p. 2; Section 4, p. 3 | Enforces RBAC. |
| ENT-03 | Consent Record | id, user_id, consent_type, granted_at, withdrawn_at | granted -> withdrawn | User entry | Personal | STATED | Section 4, p. 3; Section 7 B50, p. 10 | Withdrawal mechanism logged in GAP-21. |
| ENT-04 | Candidate Profile | id, user_id, full_name, contact_details, education, experience, skills, languages, projects, completion_score | draft -> active -> archived | User entry | Personal | STATED | Section 4, p. 3; Section 5 RG3 & RG6, p. 4 | Core candidate profile. |
| ENT-05 | Resume and Self-Assessment | id, candidate_id, template_id, version_no, resume_body, assessment_id, score | draft -> published -> archived | User entry | Personal | CONFLICTING | Section 2, p. 2; Section 4, p. 3 | Core Workflow vs Tier 2 Expected (GAP-05). |
| ENT-06 | Employer and Client Organisation | id, parent_org_id, company_name, locations, tax_id, tax_id_country, tax_id_type, verification_status, account_status | registered -> pending_verification -> verified -> suspended | User entry | Sensitive | STATED | Section 4, p. 3; Section 5 RG3 & RG6, p. 4; Section 6, p. 5 | Tax identifiers classified Sensitive. |
| ENT-07 | Recruiter Mapping | id, recruiter_user_id, organisation_id, effective_from, effective_to, is_active | active -> ended | User entry | Internal | STATED | Section 4, p. 3; Section 7 B34, p. 8 | Effective-dated own-company scope. |
| ENT-08 | Job Requirement | id, organisation_id, job_category_code, title, description, positions_count, min_salary, max_salary, currency_code, is_open_to_consultants, publish_state | draft -> published -> closed | User entry | Public | STATED | Section 2, p. 2; Section 4, p. 3; Section 5 RG2 & RG3, p. 4 | Supports all 8 job categories. |
| ENT-09 | Screening Questionnaire | id, job_requirement_id, questions_payload, is_active | draft -> attached -> archived | User entry | Public | STATED | Section 2, p. 2; Section 7, p. 6 | Attached to job requirements. |
| ENT-10 | Job Application | id, job_requirement_id, candidate_id, questionnaire_response, pipeline_stage, applied_at | applied -> shortlisted -> interviewed -> offered -> joined \| rejected | User entry | Personal | STATED | Section 4, p. 3; Section 7 B61, p. 11 | Full-scale target: 100M rows. |
| ENT-11 | Sourcing and Consultant Request | id, job_requirement_id, consultant_user_id, request_status, decided_by, decided_at | requested -> accepted \| declined | User entry | Internal | STATED | Section 2, p. 2; Section 4, p. 3; Section 7 B37, p. 9 | Gated by consultant openness. |
| ENT-12 | Bulk Outreach Batch and Recipient | id, sender_user_id, organisation_id, job_requirement_id, recipient_candidate_id, delivery_status, credits_used | created -> queued -> sent -> delivered \| failed | User entry | Personal | STATED | Section 2, p. 2; Section 7 B37, p. 9 | Excludes blocked candidates. |
| ENT-13 | Blocking List Entry | id, blocker_user_id, blocked_entity_type, blocked_entity_id, created_at, deleted_at | active -> unblocked | User entry | Personal | CONFLICTING | Section 2, p. 2; Section 3, p. 2; Section 4, p. 3 | Mandatory rule vs Tier 2 Expected (GAP-05). |
| ENT-14 | Subscription Plan and Licence | id, organisation_id, plan_id, start_date, end_date, max_users, max_devices_per_user, status | active -> renewed \| cancelled \| expired | User entry | Internal | STATED | Section 4, p. 3; Section 5 RG9 & RG10, p. 4 | Non-overlapping periods per licence. |
| ENT-15 | Registered Device and Session | id, user_id, licence_id, device_identifier, started_at, last_activity_at, ended_at, revocation_reason | active -> expired \| revoked | Calculated | Personal | STATED | Section 4, p. 3; Section 5 RG9, p. 4 | Enforces concurrent device cap. |
| ENT-16 | Payment Order and Invoice | id, organisation_id, subscription_id, gateway_txn_ref, amount, currency_code, payment_status, invoice_no | initiated -> pending -> succeeded \| failed \| refunded | External system | Sensitive | STATED | Section 4, p. 3; Section 5 RG6, p. 4; Section 6, p. 5 | Payment references classified Sensitive; no card/bank data. |
| ENT-17 | Wallet and Append-Only Credit Ledger | id, wallet_id, organisation_id, entry_type, amount_credits, reference_entry_id, reason_code, created_at | posted (append-only) | Calculated | Sensitive | STATED | Section 4, p. 3; Section 5 RG10, p. 4 | Strictly append-only. |
| ENT-18 | Profile View and Download History | id, actor_user_id, candidate_id, event_type, credit_ledger_id, occurred_at | recorded (append-only) | Calculated | Personal | STATED | Section 4, p. 3; Section 5 RG10, p. 4 | Strictly append-only. |
| ENT-19 | Gig Worker Profile | id, user_id, service_offerings, availability_windows, charge_rate, currency_code, is_active | draft -> active -> unavailable | User entry | Personal | STATED | Section 2, p. 2; Section 4, p. 3 | Separate from permanent/temp candidate profile. |
| ENT-20 | Gig Request | id, requester_org_id, title, start_at, end_at, pricing_type, price_amount, currency_code, status | draft -> open -> assigned -> completed \| cancelled | User entry | Public | STATED | Section 2, p. 2; Section 4, p. 3 | Check constraint `end_at >= start_at`. |
| ENT-21 | Gig Application and Assignment | id, gig_request_id, gig_worker_id, application_status, external_handoff_ref, fulfilment_status, estimated_earnings, total_earnings, projected_earnings, rating_score | applied -> accepted \| rejected -> handed_off -> in_fulfilment -> completed -> rated | External system | Personal | STATED | Section 2, p. 2; Section 4, p. 3; Section 6, p. 5 | Non-overlapping accepted windows per worker. |
| ENT-22 | Gig Favourite and Blacklist Entry | id, requester_org_id, gig_worker_id, list_type, created_at | active -> removed | User entry | Internal | STATED | Section 2, p. 2; Section 4, p. 3 | Controls gig selection filtering. |
| ENT-23 | Notification Preference and Delivery | id, user_id, channel_code, alert_criteria, language_code, delivery_status, provider_ref, sent_at | queued -> sent -> delivered \| failed | External system | Personal | STATED | Section 4, p. 3; Section 6, p. 5 | High-volume write path; partitioned in B73. |
| ENT-24 | Support Ticket and FAQ | id, user_id, ticket_subject, ticket_status, faq_key, language_code | open -> in_progress -> resolved -> closed | User entry | Internal | CONFLICTING | Section 2, p. 2; Section 4, p. 3 | Core Workflow vs Tier 2 Expected (GAP-05). |
| ENT-25 | Audit Trail and Error Log | id, actor_user_id, action_code, entity_type, entity_id, occurred_at, error_code, payload_summary | recorded (append-only) | Calculated | Internal | STATED | Section 3, p. 2; Section 4, p. 3; Section 5 RG4 & RG9, p. 4 | Immutable audit evidence. |
| ENT-26 | Master Data Lookup and UI Translation | id, domain_code, item_code, language_code, display_name, sort_order, is_active | active -> inactive | User entry | Public | STATED | Section 4, p. 3; Section 5 RG3 & RG7, p. 4 | Reference codes and UI labels. |

#### Relationships (F5.3)

| From | Relationship | To | Source |
| --- | --- | --- | --- |
| ENT-01 | Many to many | ENT-02 | Section 7 B27, p. 8 |
| ENT-01 | One to many | ENT-03 | Section 7 B53, p. 10 |
| ENT-01 | One to one | ENT-04 | Section 4, p. 3; Section 7, p. 6 |
| ENT-04 | One to many | ENT-05 | Section 4, p. 3 |
| ENT-01 | One to one | ENT-19 | Section 2, p. 2; Section 4, p. 3 |
| ENT-06 | One to many | ENT-06 | Section 4, p. 3; Section 7 B28, p. 8 |
| ENT-06 | One to many | ENT-07 | Section 7 B28 & B34, p. 8 |
| ENT-01 | One to many | ENT-07 | Section 7 B28, p. 8 |
| ENT-06 | One to many | ENT-08 | Section 4, p. 3; Section 7, p. 6 |
| ENT-08 | One to many | ENT-09 | Section 2, p. 2; Section 7, p. 6 |
| ENT-08 | One to many | ENT-10 | Section 4, p. 3; Section 7, p. 6 |
| ENT-04 | One to many | ENT-10 | Section 4, p. 3; Section 7, p. 6 |
| ENT-08 | One to many | ENT-11 | Section 7 B40, p. 9 |
| ENT-01 | One to many | ENT-11 | Section 7 B40, p. 9 |
| ENT-08 | One to many | ENT-12 | Section 7 B40, p. 9 |
| ENT-04 | One to many | ENT-12 | Section 7 B40, p. 9 |
| ENT-01 | One to many | ENT-13 | Section 7 B53, p. 10 |
| ENT-06 | One to many | ENT-14 | Section 7 B41, p. 9 |
| ENT-14 | One to many | ENT-15 | Section 7 B39, p. 9 |
| ENT-01 | One to many | ENT-15 | Section 7 B39, p. 9 |
| ENT-14 | One to many | ENT-16 | Section 7 B41, p. 9 |
| ENT-06 | One to many | ENT-17 | Section 4, p. 3; Section 7 B41, p. 9 |
| ENT-16 | One to many | ENT-17 | Section 4, p. 3; Section 5 RG10, p. 4 |
| ENT-04 | One to many | ENT-18 | Section 4, p. 3; Section 5 RG10, p. 4 |
| ENT-17 | One to many | ENT-18 | Section 4, p. 3; Section 5 RG10, p. 4 |
| ENT-06 | One to many | ENT-20 | Section 2, p. 2; Section 4, p. 3 |
| ENT-20 | One to many | ENT-21 | Section 7 B29, p. 8 |
| ENT-19 | One to many | ENT-21 | Section 7 B29, p. 8 |
| ENT-06 | One to many | ENT-22 | Section 2, p. 2; Section 4, p. 3 |
| ENT-19 | One to many | ENT-22 | Section 2, p. 2; Section 4, p. 3 |
| ENT-01 | One to many | ENT-23 | Section 7 B51, p. 10 |
| ENT-01 | One to many | ENT-24 | Section 4, p. 3; Section 7 B48, p. 10 |
| ENT-01 | One to many | ENT-25 | Section 7 B53, p. 10 |
| ENT-26 | One to many | ENT-08 | Section 4, p. 3; Section 5 RG3, p. 4 |

## 4. Non-functional requirements

### 4.1 Scalability (N1)

| ID | Sub-parameter | Target and unit | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SCA-01 | N1.1 Total users | 10,000,000 candidate profiles (full-scale target); 1,000,000 candidate profiles (laptop seed); non-candidate user counts NOT STATED. | Whole system | STATED | Section 1, p. 2; Section 6, p. 5 | Extrapolated from laptop seed to full scale. |
| NFR-SCA-02 | N1.2 Peak users | NOT STATED | Whole system | NOT STATED | Section 6, p. 5 | Not counted; logged in GAP-18. |
| NFR-SCA-03 | N1.3 Data volume | Full-scale target: 10,000,000 candidate profiles, 1,000,000 job requirements, 100,000,000 applications; Laptop seed: 1,000,000 candidate profiles, 100,000 job requirements, 5,000,000 applications. | Whole system | STATED | Section 6, p. 5 | Partitioning required for applications and notifications (B73). |
| NFR-SCA-04 | N1.4 Growth | NOT STATED | Whole system | NOT STATED | Section 6, p. 5 | Not counted; logged in GAP-18. |
| NFR-SCA-05 | N1.5 Response time | NOT STATED (Section 10 referenced in B70 for p50, p95, p99 latency benchmarks is missing from the Docket). | Whole system | NOT STATED | Section 7 B70, p. 11 | Not counted; logged in GAP-19. |
| NFR-SCA-06 | N1.6 Availability | NOT STATED | Whole system | NOT STATED | Section 6, p. 5 | Not counted; logged in GAP-18. |

### 4.2 Compliance (N2)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-CMP-01 | N2.1 Law or standard | NOT STATED | Whole system | NOT STATED | Whole Docket | Not counted (Q18 = 0); logged in GAP-20. |
| NFR-CMP-02 | N2.2 Obligation | Classify every column as Public, Internal, Personal, or Sensitive; protect Sensitive data (national IDs, tax IDs, bank/payment references, credentials) via encryption, tokenisation, or masking; never store raw card/bank data or clear-text national identity numbers. | Whole system | STATED | Section 5 RG6, p. 4; Section 6, p. 5; Section 7 B75–B77, p. 11 | Enforced per module in Phase 5. |
| NFR-CMP-03 | N2.3 Consent | Capture and store user consent records (consent purposes and withdrawal workflow NOT STATED). | MOD-04 | STATED | Section 4, p. 3; Section 7 B50 & B53, p. 10 | Missing consent withdrawal details logged in GAP-21. |
| NFR-CMP-04 | N2.4 Data retention | State and implement retention rules for candidate data per entity, including deletion on request and on inactivity (numeric retention duration NOT STATED). | MOD-02 | STATED | Section 5 RG4, p. 4 | Missing numeric duration logged in GAP-21. |
| NFR-CMP-05 | N2.5 Data location | NOT STATED | Whole system | NOT STATED | Whole Docket | Not counted; logged in GAP-20. |
| NFR-CMP-06 | N2.6 Audit evidence | Maintain append-only audit trail of every sensitive action, device-limit breach, and session revocation, plus append-only payment, wallet, profile view, and profile download histories. | Whole system | STATED | Section 3, p. 2; Section 5 RG4, RG9 & RG10, p. 4 | Application users cannot update or delete audit records. |

### 4.3 Security (N3)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SEC-01 | N3.1 Sign-in | Password (with password hashing; one-time code, SSO, and MFA are NOT STATED). | Whole system | STATED | Section 7 B78, p. 11 | Additional auth factors logged in GAP-22. |
| NFR-SEC-02 | N3.2 Access control | Both (By role across 9 roles and By attribute for recruiter own-company scope, consultant-open gate, and candidate blocking invisibility, enforced in DB or access layer). | Whole system | STATED | Section 3, p. 2; Section 7 B78–B79, p. 11 | Verified via module access tests. |
| NFR-SEC-03 | N3.3 Encryption | At rest (encryption, tokenisation, or masking for Sensitive columns and PII; in-transit encryption requirement is NOT STATED). | Whole system | INFERRED | Section 5 RG6, p. 4; Section 7 B75–B77, p. 11 | Inferred At rest from column-level PII protection; in-transit TLS logged in GAP-22. |
| NFR-SEC-04 | N3.4 Audit log | Record every sensitive action, device-limit violation attempt, device/session revocation, and system error in an append-only audit trail. | Whole system | STATED | Section 3, p. 2; Section 4, p. 3; Section 5 RG4 & RG9, p. 4 | Append-only enforcement mandatory. |
| NFR-SEC-05 | N3.5 Threat protection | Document schema threat model and enforce role-based access control, audit trail, password hashing, and session controls, verified by access and audit tests. | Whole system | STATED | Section 7 B78–B79, p. 11 | Mandatory Phase 5 Milestone 22 deliverable. |
| NFR-SEC-06 | N3.6 Backup and recovery | NOT STATED (Section 10 referenced in B80 for RTO target is missing from the Docket; RPO is also NOT STATED). | Whole system | NOT STATED | Section 7 B80, p. 11 | Not counted; logged in GAP-19. |

### 4.4 User experience (N4)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-UX-01 | N4.1 Devices | NOT STATED | Whole system | NOT STATED | Section 4, p. 3; Section 5 RG9, p. 4 | Not counted; logged in GAP-23. |
| NFR-UX-02 | N4.2 Accessibility | NOT STATED | Whole system | NOT STATED | Whole Docket | Not counted; logged in GAP-23. |
| NFR-UX-03 | N4.3 Languages | Multilingual UI supported end-to-end in UTF-8 via keyed translation tables with default-language fallback and language-tagged user content (exact language list NOT STATED). | Whole system | STATED | Section 1, p. 2; Section 5 RG3 & RG7, p. 4 | Exact languages logged in GAP-24. |
| NFR-UX-04 | N4.4 Ease of use | NOT STATED | Whole system | NOT STATED | Whole Docket | Not counted; logged in GAP-23. |
| NFR-UX-05 | N4.5 Notifications | Job alerts and workflow status notifications delivered via Email, SMS, and Messaging app providers according to user preferences. | MOD-10 | STATED | Section 2, p. 2; Section 4, p. 3; Section 6, p. 5 | Delivery status tracked per notification. |
| NFR-UX-06 | N4.6 Error help | NOT STATED | Whole system | NOT STATED | Section 4, p. 3 | Not counted; logged in GAP-23. |

### 4.5 Multi-tenancy (N5)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-MT-01 | N5.1 Tenancy needed | Yes | Whole system | INFERRED | Section 3, p. 2; Section 4, p. 3; Section 7, p. 6 | Inferred Yes from multi-organisation accounts, hierarchies, account admins, licences, and own-company recruiter isolation. |
| NFR-MT-02 | N5.2 Tenant | Employer or client organisation account (including its organisation hierarchy, mapped recruiters, subscription licences, and wallet). | Whole system | INFERRED | Section 4, p. 3; Section 7, p. 6 | Inferred from Organisation and account module. |
| NFR-MT-03 | N5.3 Data separation | Shared tables | Whole system | INFERRED | Section 3, p. 2; Section 5 RG2, p. 4; Section 7, p. 6 | Inferred shared operational tables isolated via organisation foreign keys and DB/access-layer rules. |
| NFR-MT-04 | N5.4 Tenant settings | Organisation profile, locations, hierarchy, effective-dated recruiter mappings, subscription plans, and per-job consultant openness. | MOD-05 | INFERRED | Section 4, p. 3; Section 7, p. 6 | Inferred from Organisation and account and Jobs modules. |
| NFR-MT-05 | N5.5 Tenant administrator | Account Admin manages employer organisation profile, account status, hierarchy, recruiter mapping, subscription licences, and seat allocation. | MOD-05 | STATED | Section 3, p. 2; Section 4, p. 3; Section 7, p. 6 | Explicitly named Account Admin role. |
| NFR-MT-06 | N5.6 Tenant limits | Positive-integer maximum users per subscription licence and maximum active devices per user (exact numeric cap values per plan NOT STATED). | MOD-07 | STATED | Section 4, p. 3; Section 5 RG9, p. 4 | Exact plan caps logged in GAP-25. |

## 5. Links

| Feature | Business requirement it meets | Business rules that control it | Entities it uses |
| --- | --- | --- | --- |
| FEA-01 | BRQ-06 | BR-14 | ENT-26 |
| FEA-02 | BRQ-01, BRQ-02 | BR-01, BR-05, BR-06, BR-15 | ENT-01, ENT-03, ENT-25 |
| FEA-03 | BRQ-04, BRQ-06 | BR-01, BR-06, BR-11 | ENT-01, ENT-14, ENT-15, ENT-25 |
| FEA-04 | BRQ-04, BRQ-06 | BR-01, BR-06, BR-11 | ENT-15, ENT-25 |
| FEA-05 | BRQ-01, BRQ-02, BRQ-05 | BR-01, BR-14 | ENT-01, ENT-04, ENT-26 |
| FEA-06 | BRQ-02, BRQ-05 | BR-01 | ENT-04, ENT-05 |
| FEA-07 | BRQ-01, BRQ-02, BRQ-03 | BR-01 | ENT-04, ENT-08, ENT-09, ENT-10, ENT-26 |
| FEA-08 | BRQ-01, BRQ-02 | BR-01, BR-02 | ENT-04, ENT-08, ENT-10 |
| FEA-09 | BRQ-01, BRQ-05, BRQ-06 | BR-01, BR-06, BR-16 | ENT-06, ENT-25, ENT-26 |
| FEA-10 | BRQ-06 | BR-01, BR-02, BR-14, BR-16 | ENT-01, ENT-06, ENT-07 |
| FEA-11 | BRQ-01, BRQ-03 | BR-01, BR-02, BR-03, BR-14 | ENT-06, ENT-08, ENT-26 |
| FEA-12 | BRQ-01 | BR-01, BR-02 | ENT-08, ENT-09 |
| FEA-13 | BRQ-01, BRQ-04 | BR-01, BR-02, BR-04, BR-12 | ENT-04, ENT-08, ENT-13, ENT-17, ENT-18 |
| FEA-14 | BRQ-01, BRQ-04 | BR-01, BR-02, BR-04, BR-12 | ENT-04, ENT-08, ENT-12, ENT-13, ENT-17 |
| FEA-15 | BRQ-03 | BR-01, BR-03, BR-04 | ENT-01, ENT-08, ENT-11 |
| FEA-16 | BRQ-02, BRQ-06 | BR-01, BR-04, BR-06 | ENT-01, ENT-04, ENT-06, ENT-13, ENT-25 |
| FEA-17 | BRQ-04 | BR-01, BR-11, BR-13, BR-14 | ENT-06, ENT-14, ENT-15 |
| FEA-18 | BRQ-04 | BR-06, BR-12, BR-14, BR-15 | ENT-06, ENT-14, ENT-16, ENT-17 |
| FEA-19 | BRQ-04, BRQ-06 | BR-06, BR-12, BR-14 | ENT-06, ENT-16, ENT-17, ENT-18 |
| FEA-20 | BRQ-02, BRQ-06 | BR-01 | ENT-01, ENT-23, ENT-26 |
| FEA-21 | BRQ-02 | BR-01 | ENT-01, ENT-24, ENT-26 |
| FEA-22 | BRQ-03, BRQ-05 | BR-08, BR-14 | ENT-01, ENT-19, ENT-26 |
| FEA-23 | BRQ-03 | BR-07, BR-08, BR-09, BR-14 | ENT-06, ENT-19, ENT-20, ENT-21, ENT-22 |
| FEA-24 | BRQ-03 | BR-10, BR-14 | ENT-20, ENT-21 |
| FEA-25 | BRQ-03 | BR-01 | ENT-06, ENT-19, ENT-22 |
| FEA-26 | BRQ-06 | BR-06 | ENT-01, ENT-25 |

| Obligation | Entities covered |
| --- | --- |
| NFR-CMP-02 | ENT-01, ENT-04, ENT-05, ENT-06, ENT-10, ENT-12, ENT-13, ENT-15, ENT-16, ENT-17, ENT-18, ENT-19, ENT-21, ENT-23 |
| NFR-CMP-03 | ENT-01, ENT-03 |
| NFR-CMP-04 | ENT-01, ENT-04, ENT-05, ENT-10, ENT-19, ENT-21 |
| NFR-CMP-06 | ENT-15, ENT-16, ENT-17, ENT-18, ENT-25 |

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| GAP-01 | NOT STATED: Sections 8 (KPIs), 10 (performance latency and RTO targets), and 12 (laptop scaling reference) are cited in the Docket but absent from the PDF. | Section 1, p. 2; Section 7 B49, B70, B80, p. 6–11 | Can Northbridge Workforce Systems supply the missing Sections 8, 10, and 12? | Northbridge Workforce Systems | NOT STATED |
| GAP-02 | NOT STATED: Docket document version number and publication date are missing. | Section 1 Document details | What is the official version number and publication date of the Hackathon Project Docket? | Northbridge Workforce Systems | NOT STATED |
| GAP-03 | CONFLICTING: Section 7 p. 6 states "eleven modules in total: three common... six individual", whereas the module table lists 3 common + 8 individual = 11 modules. | Section 7, p. 6 | Should the module summary text be corrected to 3 common and 8 individual modules? | Northbridge Workforce Systems | NOT STATED |
| GAP-04 | CONFLICTING: Phase and owner assignments conflict between the Section 7 module table (p. 6) and Phase 2/4 backlogs (p. 8, 10) for MOD-04, MOD-06, MOD-10, and MOD-11. | MOD-04, MOD-06, MOD-10, MOD-11 | Which phase schedule and module ownership table is authoritative for delivery planning? | Northbridge Workforce Systems | NOT STATED |
| GAP-05 | CONFLICTING: Resumes/assessments, blocking lists, and support tickets/FAQs are listed as Core Workflows in Section 2 (and blocking is mandatory in Section 3), but placed in Tier 2 Expected domains in Section 4. | FEA-06, FEA-16, FEA-21, WF-07, WF-10, ENT-05, ENT-13, ENT-24 | Should resumes/assessments, blocking lists, and support tickets/FAQs be promoted to Tier 1 Mandatory domains? | Northbridge Workforce Systems | NOT STATED |
| GAP-06 | NOT STATED: Workflows, permissions, and campus/fresher hiring steps for Placement Officer (TPO) are not defined. | ACT-09, ROL-09 | What exact workflow steps, entities, and access rights apply to the Placement Officer (TPO) role? | Northbridge Workforce Systems | NOT STATED |
| GAP-07 | NOT STATED: Data ownership, outage failure behaviour, webhook retry/idempotency keys, and audit payload format for Payment Gateway are marked Participant decision. | ACT-10, WF-08.2 | What failure fallback, idempotency key strategy, and reconciliation timeout must be enforced for Payment Gateway outages? | Solution Architect | NOT STATED |
| GAP-08 | NOT STATED: Failure behaviour, idempotency, and retry policies for Identity Verification Service and Company Registration & Tax Verification Service are marked Participant decision. | ACT-11, ACT-12, WF-01.2, WF-03.2 | Can candidates or employers proceed in a pending state if external identity or tax verification services are unavailable? | Solution Architect | NOT STATED |
| GAP-09 | NOT STATED: Outage handling, handoff idempotency, reconciliation frequency, and conflict resolution for the External Gig Fulfilment System are marked Participant decision. | ACT-13, ACT-21, WF-11.5, WF-11.6 | What retry/idempotency rules and reconciliation cadence govern gig handoffs and earnings updates from the external fulfilment system? | Solution Architect | NOT STATED |
| GAP-10 | NOT STATED: Outage retry policy, dead-letter handling, credit-refund rules on failed bulk outreach, and audit retention window for message bodies are not stated for Messaging & Notification Providers. | ACT-15, WF-05.6, WF-09.3 | How long may notification message bodies be retained for audit, and are outreach credits refunded when external delivery fails? | Product Owner | NOT STATED |
| GAP-11 | NOT STATED: Field-level sync direction and conflict resolution rules for Legacy Job & Candidate Systems are marked Participant decision. | ACT-14 | For each synced field between Talentra and legacy systems, which system is source of truth and how are conflicts resolved? | Data Architect | NOT STATED |
| GAP-12 | NOT STATED: Architectural choice of whether gigs share the core job/application schema or sit in a separate subsystem is deferred to participants. | WF-11.2, MOD-06 | Which gig schema model (shared vs separate subsystem) is approved for Talentra's operational and analytical layers? | Data Architect | NOT STATED |
| GAP-13 | NOT STATED: Credit pricing schedule for job postings, profile downloads, and bulk outreach, plus credit reservation/hold behaviour, are not stated. | WF-03.5, WF-05.3, WF-05.5, WF-08.4 | How many credits are consumed per job posting, profile download, and bulk outreach recipient, and are credits reserved before completion? | Product Owner | NOT STATED |
| GAP-14 | NOT STATED: Allowed job application pipeline transitions (skipping stages, reverting stages, candidate withdrawal, rejection reason codes) are not stated. | WF-02.3, ENT-10 | Must applications follow strict sequential stage transitions, and can candidates withdraw an active application? | Product Owner | NOT STATED |
| GAP-15 | NOT STATED: Questionnaire mandatory-answer rules and automated screening/knockout behaviour during job application are not stated. | WF-02.2, WF-04.3 | Can screening questionnaires automatically reject or shortlist applications based on candidate answers? | Product Owner | NOT STATED |
| GAP-16 | NOT STATED: Session idle timeout duration and login-limit policy (strict reject vs force-evict oldest active session) are not stated. | WF-12.2, WF-12.5 | What is the session idle expiry duration, and should hitting the device limit strictly reject the new login or allow evicting an existing session? | Security Architect | NOT STATED |
| GAP-17 | NOT STATED: Numeric success measures for candidate retention (BRQ-02) and gig/subscription revenue (BRQ-03, BRQ-04) are not stated. | BRQ-02, BRQ-03, BRQ-04 | What numeric targets define success for candidate retention and platform monetisation? | Northbridge Workforce Systems | NOT STATED |
| GAP-18 | NOT STATED: Peak concurrent users, annual data/user growth rate, and monthly availability SLA are not stated. | NFR-SCA-02, NFR-SCA-04, NFR-SCA-06 | What are the target peak concurrent users, annual growth percentage, and monthly availability SLA? | Northbridge Workforce Systems | NOT STATED |
| GAP-19 | NOT STATED: Target query response times (p50/p95/p99) and backup/recovery RTO and RPO targets are not stated due to missing Section 10. | NFR-SCA-05, NFR-SEC-06 | What are the required p50/p95/p99 query latencies and database RTO/RPO targets? | Northbridge Workforce Systems | NOT STATED |
| GAP-20 | NOT STATED: Applicable privacy/financial laws and standards (e.g., DPDP, GDPR, PCI-DSS) and data residency location are not stated. | NFR-CMP-01, NFR-CMP-05 | Which legal/regulatory standards apply to Talentra and in which country or region must data reside? | Legal and Compliance | NOT STATED |
| GAP-21 | NOT STATED: Specific consent purposes, consent withdrawal workflow, and numeric per-entity candidate data retention/inactivity periods are not stated. | NFR-CMP-03, NFR-CMP-04 | What consent purposes are required, how does a user withdraw consent, and after how many months of inactivity is candidate data deleted? | Legal and Compliance | NOT STATED |
| GAP-22 | NOT STATED: In-transit encryption protocol (e.g., TLS version) and whether OTP, SSO, or MFA sign-in is required are not stated. | NFR-SEC-01, NFR-SEC-03 | Is TLS required for all data in transit, and will OTP, SSO, or MFA be required for privileged roles? | Security Architect | NOT STATED |
| GAP-23 | NOT STATED: Supported client device form factors (Web/Mobile/Tablet), WCAG accessibility level, ease-of-use targets, and user-facing error help standards are not stated. | NFR-UX-01, NFR-UX-02, NFR-UX-04, NFR-UX-06 | Which UI device form factors, WCAG level, task-completion targets, and error message standards apply? | Product Owner | NOT STATED |
| GAP-24 | NOT STATED: Exact list of supported UI languages and the default fallback language are not stated. | NFR-UX-03, WF-09.2 | Which UI languages must be supported at launch and which language serves as the default fallback? | Product Owner | NOT STATED |
| GAP-25 | NOT STATED: Numeric limits for maximum users per licence and maximum devices per user across subscription tiers are not stated. | NFR-MT-06 | What are the numeric user and device caps for each subscription plan tier? | Product Owner | NOT STATED |
| GAP-26 | NOT STATED: Support ticket mandatory fields, SLA targets, escalation paths, and FAQ publishing approval workflow are not stated. | WF-10.2, WF-10.3 | What ticket categories, resolution SLAs, and FAQ approval steps are required for support operations? | Product Owner | NOT STATED |
| GAP-27 | NOT STATED: Unblocking workflow, employer-initiated blocking of users, and whether blocked recruiters see an error or silent omission are not stated. | WF-07.2 | Can candidates unblock previously blocked parties, and can employers/recruiters block candidates or other companies? | Product Owner | NOT STATED |
| GAP-28 | NOT STATED: Gig cancellation, dispute handling, rating scale bounds, and post-completion rating eligibility window are not stated. | WF-11.6, WF-11.7 | What rating scale applies to completed gigs, and how are mid-fulfilment gig cancellations or disputes reconciled? | Product Owner | NOT STATED |

## 7. Text left out

| Source | What it covers | Why it was left out |
| --- | --- | --- |
| Cover page, p. 1 | Hackathon logistics (duration 2 days, team size 3 to 5, confidentiality notice). | Not a product or workflow requirement. |
| Section 1 Out of scope, p. 2 | Explicit exclusions: building UI, live external service integration, loading 10M profiles on a laptop, and ETL/data migration execution. | Out of scope for hackathon delivery. |
| Section 4 Tier 3, p. 3; Section 7 Stretch, p. 6 | Optional Tier 3 reference domains (salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, feature flags). | Optional stretch coverage not assigned to a core module. |
| Section 5 Rule groups 1 & 8, p. 4 | Physical database naming standards (`snake_case`, singular table names, `idx_`/`uq_` prefixes, partition/view naming, reserved keyword check). | Belongs to later logical/physical database design steps. |
| Section 5 Rule group 5, p. 4 | Nullability justification and prohibition of sentinel values (`0`, `"NA"`, empty string). | Belongs to later data dictionary and schema design steps. |
| Section 6 Environment & Sizing, p. 5 | Participant laptop hardware recommendations (16–32 GB RAM, 8 cores, 512 GB SSD, Docker) and synthetic data generator deliverable. | Hackathon execution logistics rather than business workflow requirements. |
| Section 7 Milestones 1–23, p. 7–11 | Detailed hackathon task backlogs (B1–B82) and Gate 2 review checklist. | Project execution schedule; individual domain rules extracted into Sections 3 and 4. |
| Page 12 | Closing motivational message ("Good luck..."). | Not a requirement. |

## 8. Words and short forms

| Term | Meaning in this project |
| --- | --- |
| Account Admin | Tenant-level administrator managing an employer organisation's account, hierarchy, recruiters, licences, seats, and wallet. |
| Append-only ledger | A table (audit trail, payment ledger, wallet ledger, profile view/download history) where records are only inserted and never updated or deleted; corrections are new offsetting entries. |
| Consultant openness | A mandatory boolean flag on a job requirement indicating whether freelance consultants may view and request to source candidates for it. |
| E.164 | International telephone numbering format storing country code plus subscriber number alongside a separate country field. |
| Gig fulfilment boundary | Integration boundary where Talentra hands off an accepted gig via a reference ID to an external fulfilment system and reconciles status and earnings without running fulfilment itself. |
| One-way bidding | Gig marketplace rule where only gig workers apply to gig requests and requesters accept or reject; bids do not flow in both directions. |
| OSG | Output Schema Graph; the structured 9-section requirement and workflow specification format used in this project. |
| RTO | Recovery Time Objective; maximum acceptable downtime during database restore (referenced in Section 7 B80 via missing Section 10). |
| TPO | Training and Placement Officer (Placement Officer); institutional actor coordinating campus and fresher hiring. |
| UTF-8 | Unicode character encoding required end-to-end across all text fields to support multilingual UI and user-entered content. |

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
| --- | --- | --- | --- | --- | --- |
| 0.1 (Trial 1) | 2026-12-31 | First complete Phase 1 Step 5 Business Workflow Analysis OSG fill covering all 10 Core Workflows, Gig Marketplace lifecycle, and Licensed Device/Session Login & Revocation. | 187 counted items added (160 STATED, 12 INFERRED, 15 CONFLICTING) and 28 open gaps logged. | Prompt 2 Trial Run 1 on unchanged mentor reference OSG template. | Gemini Neon, step5_trial_1 |