# Requirement analysis: Talentra

## 1. Document details

| Detail | Value |
|---|---|
| Project | Talentra (Job Search and Demand Management Platform) |
| Source document | Talentra-Database-Design-Hackathon-Docket.pdf, version NOT STATED, date NOT STATED |
| OSG version used | NOT STATED |
| Prepared by | Gemini Helium (Medium), trial_2 |
| Reviewed by | NOT REVIEWED |
| Document version | 1.0 |

## 2. Requirement in numbers

Talentra is a job search and demand management platform being designed by Northbridge Workforce Systems to unify fragmented legacy systems across 8 job categories (led by gig and project-based work) at a target scale of 10 million candidate profiles. It serves candidates (including gig workers), employers, recruiters, consultants, placement officers (TPO), and administrators (plus external integration systems). The biggest gap is that several cross-referenced sections of the docket (Sections 8, 10, and 12) and key quantitative non-functional targets (peak users, growth, response time, availability, retention durations, and specific laws/languages) are missing, alongside internal phase/ownership conflicts in Section 7.

| ID | Count | Number |
|---|---|---|
| Q1 | Modules | 11 |
| Q2 | Sub-modules | 0 |
| Q3 | Features | 28 |
| Q4 | Functional requirements | 30 |
| Q5 | Stakeholders | 8 |
| Q6 | Actors | 18 |
| Q7 | Roles | 9 |
| Q8 | Workflows | 11 |
| Q9 | Business requirements | 6 |
| Q10 | Business rules | 19 |
| Q11 | Data entities | 38 |
| Q12 | Non-functional requirements (Q13 to Q17 added) | 16 |
| Q13 | Scalability requirements | 2 |
| Q14 | Compliance requirements | 3 |
| Q15 | Security requirements | 5 |
| Q16 | User experience requirements | 2 |
| Q17 | Multi-tenancy requirements | 4 |
| Q18 | Laws and standards | 0 |
| Q19 | Total items (Q1 to Q12 added) | 194 |
| Q20 | Items STATED | 182 |
| Q21 | Items INFERRED | 3 |
| Q22 | Items CONFLICTING | 9 |
| Q23 | Open gaps | 29 |

## 3. Functional requirements

### 3.1 Modules and features (F1)

#### Modules and sub-modules (F1.1, F1.2)

| ID | Name | Belongs to | Status | Source | Note |
|---|---|---|---|---|---|
| MOD-01 | Master data | Whole system | CONFLICTING | p.6 (Sec 7), p.7 (Phase 1) | Listed as Common (Phase 1) in the module table on p.6, but omitted from Phase 1 foundation tasks (B1–B23) on p.7. |
| MOD-02 | Profile | Whole system | STATED | p.6 (Sec 7), p.7 (Phase 1) | NOT APPLICABLE |
| MOD-03 | Jobs and Applications | Whole system | STATED | p.6 (Sec 7), p.7 (Phase 1) | NOT APPLICABLE |
| MOD-04 | Administration | Whole system | CONFLICTING | p.6 (Sec 7), p.8 (Phase 2), p.10 (Phase 4) | p.6 assigns credentials, sessions (identity only), audit trail, consent records, and blocking lists to Administration (Member A); p.10 moves them to shared team items (Team) in Phase 4. |
| MOD-05 | Organisation and account | Whole system | STATED | p.6 (Sec 7), p.8 (Phase 2) | NOT APPLICABLE |
| MOD-06 | Gig marketplace | Whole system | CONFLICTING | p.6 (Sec 7), p.8 (Phase 2) | Listed as Individual (Phase 3) on p.6, but scheduled in Phase 2 (Milestones 7–10) on p.8. |
| MOD-07 | Licences, seats, devices and sessions | Whole system | STATED | p.6 (Sec 7), p.9 (Phase 3) | NOT APPLICABLE |
| MOD-08 | Sourcing and consultant requests | Whole system | STATED | p.6 (Sec 7), p.9 (Phase 3) | NOT APPLICABLE |
| MOD-09 | Subscriptions, wallet, payments and download history | Whole system | STATED | p.6 (Sec 7), p.9 (Phase 3) | NOT APPLICABLE |
| MOD-10 | Notifications, preferences and community | Whole system | CONFLICTING | p.6 (Sec 7), p.10 (Phase 4) | Listed as Individual (Phase 3) owned by Assigned member on p.6, but scheduled in Phase 4 owned by Team on p.10. |
| MOD-11 | Analytics layer and reporting marts | Whole system | CONFLICTING | p.6 (Sec 7), p.10 (Phase 4) | Listed as Individual (Phase 3) owned by Assigned member on p.6, but scheduled in Phase 4 owned by Team on p.10. |
| SUB-01 | NOT APPLICABLE | NOT APPLICABLE | NOT APPLICABLE | p.6–10 (Sec 7) | Source defines 11 top-level modules and no sub-modules inside them; row not counted. |

#### Features (F1.3)

| ID | Feature | Module | Status | Source | Note |
|---|---|---|---|---|---|
| FEA-01 | Manage master data and UI translation keys | MOD-01 | STATED | p.3 (Sec 4), p.4 (Rule 7), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-02 | Candidate registration and login | MOD-04 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-03 | Candidate profile building and project listing | MOD-02 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-04 | Resume creation, versions and templates | MOD-02 | STATED | p.2 (Sec 2), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-05 | Candidate self-assessment and course enrolments | MOD-02 | STATED | p.2 (Sec 2), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-06 | Profile completion scoring, activity log and view history | MOD-02 | STATED | p.3 (Sec 4 Tier 2), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-07 | Employer and client registration, verification and organisation hierarchy | MOD-05 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-08 | Recruiter mapping to company and account administration | MOD-05 | STATED | p.2 (Sec 3), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-09 | Job requirement posting and lifecycle management | MOD-03 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-10 | Job requirement questionnaire creation | MOD-03 | STATED | p.2 (Sec 2), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-11 | Job search, application and status pipeline tracking | MOD-03 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-12 | Candidate shortlist and bookmark management | MOD-03 | STATED | p.3 (Sec 4 Tier 1 & 2), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-13 | Gig worker profile, availability and rate management | MOD-06 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-14 | Gig request posting and application review | MOD-06 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-15 | Gig handoff reconciliation, external earnings reference and ratings | MOD-06 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.5 (Sec 6), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-16 | Gig worker favourites and blacklists | MOD-06 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-17 | Candidate sourcing and bulk outreach | MOD-08 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-18 | Consultant sourcing request and employer acceptance or decline | MOD-08 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-19 | Blocking of users and companies | MOD-04 | CONFLICTING | p.2 (Sec 2 & 3), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Mandatory business rule on p.2 ("must not see that candidate") and Administration scope on p.6, but placed in Tier 2 (expected, optional with justification) on p.3. |
| FEA-20 | User, role, permission, consent and audit trail management | MOD-04 | STATED | p.2 (Sec 3), p.3 (Sec 4), p.4 (Rule 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-21 | Licence, seat allocation, device registration and session limit enforcement | MOD-07 | STATED | p.3 (Sec 4), p.4 (Rule 9), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-22 | Subscription plans, periods, renewals and cancellations | MOD-09 | STATED | p.3 (Sec 4), p.4 (Rule 10), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-23 | Wallet recharge, credit consumption, payments, invoices and refunds | MOD-09 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.4 (Rule 10), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-24 | Candidate profile download history and credit deduction | MOD-09 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.4 (Rule 10), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-25 | Notifications, job alerts and user preferences | MOD-10 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-26 | Community posts, reactions and referral tracking | MOD-10 | STATED | p.3 (Sec 4 Tier 2), p.6 (Sec 7) | NOT APPLICABLE |
| FEA-27 | Support tickets and FAQs | MOD-10 | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Listed under Core Workflows on p.2, but categorised as Tier 2 (expected, optional with justification) on p.3. |
| FEA-28 | Analytics layer and KPI reporting marts | MOD-11 | STATED | p.2 (Sec 1), p.6 (Sec 7), p.10 (Phase 4) | KPI definitions referenced in Section 8 are missing from the source. |

#### Functional requirements (F1.4, F1.5, F1.6)

| ID | Feature | The system shall | Priority | Acceptance criterion | Status | Source | Note |
|---|---|---|---|---|---|---|---|
| FR-01 | FEA-01 | Store reference master data (cities, states, countries, skills, qualifications, industries, job roles, employment types, work types, languages, enumeration codes) and UI translation keys per supported language. | Must | Every enumeration lookup has a code, display name per supported UI language, active flag, and sort order; UI keys are stored separately from user content. | STATED | p.3 (Sec 4), p.4 (Rule 3 & 7), p.6 (Sec 7) | NOT APPLICABLE |
| FR-02 | FEA-02 | Register and authenticate users with credentials and record consent records. | Must | User account is created with lowercase unique email (up to 254 characters), encrypted/hashed credential, and consent record linked to the user. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.4 (Rule 3 & 6), p.10 (B50, B59) | NOT APPLICABLE |
| FR-03 | FEA-03 | Store candidate core profile details including personal details, contact details, education, work experience, skills, languages, and projects (role, duration, outcome). | Must | A candidate profile stores all stated sections using UTF-8 text and standard domains, linked to a candidate user. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FR-04 | FEA-04 | Store candidate resume versions and resume templates. | Should INFERRED | Multiple resume versions can be stored per candidate with template reference and original language recorded. | STATED | p.2 (Sec 2), p.3 (Sec 4 Tier 2), p.4 (Rule 7) | Priority inferred from Tier 2 wording ("should be modelled"). |
| FR-05 | FEA-05 | Record candidate self-assessments, assessment scores, and course enrolments. | Should INFERRED | Assessment scores and course enrolment records link to the candidate profile. | STATED | p.2 (Sec 2), p.3 (Sec 4 Tier 2) | Priority inferred from Tier 2 wording ("should be modelled"). |
| FR-06 | FEA-06 | Track profile completion scoring, candidate activity log (login, profile update, resume download), and profile view history (which employer/recruiter viewed which candidate profile and when). | Should INFERRED | Profile view history is append-only and records actor, subject candidate, and UTC timestamp; activity log captures login, update, and download events. | STATED | p.3 (Sec 4 Tier 2), p.4 (Rule 10) | Priority inferred from Tier 2 wording ("should be modelled"). |
| FR-07 | FEA-07 | Register and verify employer and client organisations including company details, locations, tax and registration identifiers, verification status, and organisation hierarchy. | Must | Each organisation stores tax/registration identifiers as text with country and type code, verification status, and optional parent organisation link. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.4 (Rule 3), p.6 (Sec 7) | NOT APPLICABLE |
| FR-08 | FEA-08 | Manage account profiles, account administrators, account status, and effective-dated mapping of recruiters to organisations. | Must | Each recruiter is mapped to an organisation with effective dates; account administrators are linked to their account. | STATED | p.2 (Sec 3), p.3 (Sec 4), p.6 (Sec 7), p.8 (B34) | NOT APPLICABLE |
| FR-09 | FEA-09 | Create, publish, and manage job requirements across all 8 in-scope job categories with positions, requirements, publish state, status, and consultant openness flag. | Must | Job requirement stores category, positions, publish state, and consultant openness flag using lookup/boolean values. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FR-10 | FEA-10 | Create questionnaires attached to job requirements. | Must | A questionnaire record is linked to a specific job requirement. | STATED | p.2 (Sec 2), p.6 (Sec 7) | NOT APPLICABLE |
| FR-11 | FEA-11 | Support candidate job search and job application submission with status pipeline tracking (applied, shortlisted, interviewed, offered, joined, rejected). | Must | Application moves through lookup-controlled pipeline statuses and records candidate job search and application history. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FR-12 | FEA-12 | Record candidate shortlists and bookmark history for employers and recruiters. | Must | Shortlist and bookmark entries link an employer/recruiter actor to a candidate (and job requirement for shortlists) with UTC timestamp. | STATED | p.3 (Sec 4 Tier 1 & 2), p.6 (Sec 7) | NOT APPLICABLE |
| FR-13 | FEA-13 | Maintain a separate gig worker profile distinct from permanent and temporary candidates, with availability windows, service offerings, charge rates, and gig projects. | Must | Gig worker profile is stored separately from core permanent/temporary candidate profile with availability, service offerings, and fixed-precision money charge rate plus currency code. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.4 (Rule 3) | NOT APPLICABLE |
| FR-14 | FEA-14 | Post short-duration project-based gig requests with start/end window and defined price (fixed or rate-based), and allow gig workers to apply for requester accept/reject. | Must | End date is not earlier than start date (check constraint); applications flow only from gig worker to gig request (no two-way bidding). | STATED | p.2 (Sec 2), p.3 (Sec 4), p.4 (Rule 2 & 3) | NOT APPLICABLE |
| FR-15 | FEA-15 | Store gig assignment handoff reference and reconciled status from the external fulfilment system, external earnings references (estimated, total, projected), and requester ratings of completed gigs. | Must | External handoff reference and earnings figures are stored as references without executing fulfilment logic inside the platform. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.5 (Sec 6) | NOT APPLICABLE |
| FR-16 | FEA-16 | Allow requesters to maintain favourite and blacklisted gig worker lists. | Must | Requester can add and query gig workers on favourite or blacklist entries. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| FR-17 | FEA-17 | Support candidate sourcing by employers and recruiters including bulk outreach batches and individual recipients. | Must | Outreach batch links to multiple candidate recipient records with delivery/status tracking. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7), p.9 (B37) | NOT APPLICABLE |
| FR-18 | FEA-18 | Allow consultants to request to source for job requirements open to consultants, and allow employers to accept or decline each request. | Must | Database or access layer prevents consultants from acting on job requirements not marked open to consultants. | STATED | p.2 (Sec 2 & 3), p.3 (Sec 4), p.9 (B46) | NOT APPLICABLE |
| FR-19 | FEA-19 | Allow candidates to block employers, recruiters, or consultants, and support blocking of users and companies. | Must | Blocked party query results exclude the blocker's candidate profile. | CONFLICTING | p.2 (Sec 2 & 3), p.3 (Sec 4 Tier 2), p.10 (B59) | Mandatory rule on p.2 ("Must Honour"), but Tier 2 ("should be modelled") on p.3. |
| FR-20 | FEA-20 | Enforce role-based permissions in the database or access layer and prohibit recruiters from registering candidates on a candidate's behalf. | Must | Every privilege check is enforced outside the UI alone; recruiter role cannot create candidate accounts. | STATED | p.2 (Sec 3), p.4 (Rule 4), p.8 (B33) | NOT APPLICABLE |
| FR-21 | FEA-20 | Record every sensitive action in an append-only audit trail and log system errors. | Must | Application users cannot update or delete audit records; sensitive actions create a new audit row. | STATED | p.2 (Sec 3), p.3 (Sec 4), p.4 (Rule 4) | NOT APPLICABLE |
| FR-22 | FEA-21 | Manage subscription licences with explicit positive-integer maximum users and maximum devices per user, and track seat allocation per licence. | Must | Check constraints enforce max users > 0 and max devices per user > 0. | STATED | p.3 (Sec 4), p.4 (Rule 9), p.6 (Sec 7) | NOT APPLICABLE |
| FR-23 | FEA-21 | Track registered devices, active sessions, and login history per user; enforce device limit at login; allow auditable device/session revocation. | Must | Active (non-expired, non-revoked) session count cannot exceed licence device limit under concurrent logins; exceeded attempts and revocations are audited. | STATED | p.3 (Sec 4), p.4 (Rule 2 & 9), p.9 (B45) | NOT APPLICABLE |
| FR-24 | FEA-22 | Manage subscription plans, entitlements per plan, subscription periods, renewals, and cancellations with non-overlapping periods per licence. | Must | Overlapping subscription periods for the same licence are rejected by a constraint or exclusion rule. | STATED | p.3 (Sec 4), p.4 (Rule 10), p.9 (B47) | NOT APPLICABLE |
| FR-25 | FEA-23 | Manage wallet balances, recharges, credit consumption (for postings, profile downloads, and outreach), payment orders, payment status, invoices, and refunds with append-only ledgers. | Must | Payment and wallet ledgers reject updates; corrections are recorded as new entries referencing the original entry. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.4 (Rule 10), p.5 (Sec 6) | NOT APPLICABLE |
| FR-26 | FEA-24 | Record append-only candidate profile download history showing actor, downloaded candidate profile, UTC timestamp, and applicable credit deduction. | Must | Download history rows cannot be updated or deleted and reference the credit deduction entry where one applies. | STATED | p.3 (Sec 4), p.4 (Rule 10), p.6 (Sec 7) | NOT APPLICABLE |
| FR-27 | FEA-25 | Store notification preferences, job alert preferences, language preference, privacy settings, and notification delivery status (without keeping message bodies longer than needed for audit). | Must | Delivery status records reference messaging provider outcome and respect user preferences and language fallback. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.5 (Sec 6), p.6 (Sec 7) | NOT APPLICABLE |
| FR-28 | FEA-26 | Store community posts, reactions, and referral tracking events. | Should INFERRED | Reactions link to posts and users; referral events link referrer and referred entity. | STATED | p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Priority inferred from Tier 2 wording ("should be modelled"). |
| FR-29 | FEA-27 | Store support tickets and FAQs. | Should INFERRED | Support ticket links to submitting user and tracks status; FAQs store question and answer content. | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Core workflow on p.2 implies Must, while Tier 2 ("should be modelled") on p.3 implies Should. |
| FR-30 | FEA-28 | Provide an analytical star schema (dimensions, facts, aggregates) prefixed separately from transactional tables for platform reporting. | Must | Analytical objects carry a distinct prefix from transactional tables and support reporting aggregates. | STATED | p.2 (Sec 1), p.4 (Rule 8), p.6 (Sec 7), p.10 (B49, B58) | KPI definitions referenced in Section 8 are missing (logged in Sec 6). |

### 3.2 Roles and actors (F2)

#### Stakeholders (F2.1)

| ID | Stakeholder | Status | Source | Note |
|---|---|---|---|---|
| STK-01 | Northbridge Workforce Systems | STATED | p.1, p.2 (Sec 1) | Platform owner operating legacy systems to be unified. |
| STK-02 | Candidates (including gig workers) | STATED | p.2 (Sec 1 & 2) | NOT APPLICABLE |
| STK-03 | Employers and client organisations | STATED | p.2 (Sec 1 & 2), p.3 (Sec 4) | NOT APPLICABLE |
| STK-04 | Recruiters | STATED | p.2 (Sec 1 & 3) | NOT APPLICABLE |
| STK-05 | Consultants (freelance recruiters) | STATED | p.2 (Sec 1 & 2) | NOT APPLICABLE |
| STK-06 | Placement officers (TPO) | STATED | p.2 (Sec 1 & 3) | NOT APPLICABLE |
| STK-07 | Administrators (Super Admin, Admin, Account Admin) | STATED | p.2 (Sec 1 & 3) | NOT APPLICABLE |
| STK-08 | Hackathon evaluation panel | STATED | p.2 (Sec 1 Scope), p.5 (Sec 6) | Reviews database design and integration boundary table. |

#### Actors (F2.2, F2.3, F2.6)

| ID | Actor | Actor type | Roles held | Goal | Status | Source | Note |
|---|---|---|---|---|---|---|---|
| ACT-01 | Super Admin | Person | ROL-01 | Platform-wide administration, master data, security and audit oversight INFERRED | STATED | p.2 (Sec 3) | Goal inferred from role name. |
| ACT-02 | Admin | Person | ROL-02 | Operational administration, verification, support and moderation INFERRED | STATED | p.2 (Sec 3) | Goal inferred from role name. |
| ACT-03 | Account Admin | Person | ROL-03 | Manage organisation account, licences, seats and billing INFERRED | STATED | p.2 (Sec 3), p.3 (Sec 4) | Goal inferred from role name and account scope. |
| ACT-04 | Guest | Person | ROL-04 | Browse public job listings and FAQs, and register INFERRED | STATED | p.2 (Sec 3) | Goal inferred from role name. |
| ACT-05 | Candidate (and gig worker) | Person | ROL-05 | Build profile/resume, search and apply to jobs or gigs, manage privacy and blocks | STATED | p.2 (Sec 2 & 3) | NOT APPLICABLE |
| ACT-06 | Employer (and gig requester) | Person | ROL-06 | Post jobs/gigs, manage hiring/gig pipeline, review consultant requests, manage wallet/subscriptions | STATED | p.2 (Sec 2 & 3) | NOT APPLICABLE |
| ACT-07 | Recruiter | Person | ROL-07 | Work on assigned company job requirements, source and contact candidates, shortlist | STATED | p.2 (Sec 2 & 3) | NOT APPLICABLE |
| ACT-08 | Consultant | Person | ROL-08 | Request to source and work on job requirements open to consultants | STATED | p.2 (Sec 2 & 3) | NOT APPLICABLE |
| ACT-09 | Placement Officer (TPO) | Person | ROL-09 | NOT STATED | STATED | p.2 (Sec 3) | Specific goals and permissions for TPO are not detailed in source (logged in Sec 6). |
| ACT-10 | Payment gateway | External system | NOT APPLICABLE | Process payment orders and return transaction references, status, and amounts | STATED | p.5 (Sec 6) | NOT APPLICABLE |
| ACT-11 | Identity verification service | External system | NOT APPLICABLE | Perform national identity checks and return verification outcome and token | STATED | p.5 (Sec 6) | NOT APPLICABLE |
| ACT-12 | Company registration and tax verification | External system | NOT APPLICABLE | Verify company registration and tax identifiers | STATED | p.5 (Sec 6) | NOT APPLICABLE |
| ACT-13 | Gig fulfilment system | External system | NOT APPLICABLE | Fulfil accepted gigs and supply reconciled assignment status and earnings figures | STATED | p.2 (Sec 2), p.5 (Sec 6) | NOT APPLICABLE |
| ACT-14 | Legacy job and candidate systems | External system | NOT APPLICABLE | Provide source data for migration and periodic sync of jobs and candidates | STATED | p.2 (Sec 1), p.5 (Sec 6) | NOT APPLICABLE |
| ACT-15 | Messaging and notification providers | External system | NOT APPLICABLE | Deliver email, SMS, and messaging app notifications and report delivery status | STATED | p.5 (Sec 6) | NOT APPLICABLE |
| ACT-16 | Social sharing platform | External system | NOT APPLICABLE | Receive outbound share links | STATED | p.5 (Sec 6) | NOT APPLICABLE |
| ACT-17 | Mapping and geolocation service | External system | NOT APPLICABLE | Provide optional coordinates and place references | STATED | p.5 (Sec 6) | NOT APPLICABLE |
| ACT-18 | Company review and salary data provider | External system | NOT APPLICABLE | Provide reference-only company review and salary data | STATED | p.5 (Sec 6) | NOT APPLICABLE |

#### Roles (F2.4)

| ID | Role | Status | Source | Note |
|---|---|---|---|---|
| ROL-01 | Super Admin | STATED | p.2 (Sec 3) | NOT APPLICABLE |
| ROL-02 | Admin | STATED | p.2 (Sec 3) | NOT APPLICABLE |
| ROL-03 | Account Admin | STATED | p.2 (Sec 3), p.3 (Sec 4) | NOT APPLICABLE |
| ROL-04 | Guest | STATED | p.2 (Sec 3) | NOT APPLICABLE |
| ROL-05 | Candidate | STATED | p.2 (Sec 3) | Includes gig workers (separate profile). |
| ROL-06 | Employer | STATED | p.2 (Sec 3) | Sub-roles inside an employer organisation are explicitly out of scope. |
| ROL-07 | Recruiter | STATED | p.2 (Sec 3) | Restricted to assigned company; cannot register candidates. |
| ROL-08 | Consultant | STATED | p.2 (Sec 3) | Restricted to job requirements open to consultants. |
| ROL-09 | Placement Officer (TPO) | STATED | p.2 (Sec 3) | Exact permissions not detailed in source (logged in Sec 6). |

#### Permissions (F2.5)

| Role | Feature | Permission | Source |
|---|---|---|---|
| ROL-01 | FEA-01 | View, Create, Edit, Delete | p.2 (Sec 3), p.6 (Sec 7) |
| ROL-01 | FEA-20 | View, Create, Edit, Approve, Delete | p.2 (Sec 3), p.6 (Sec 7) |
| ROL-01 | FEA-21 | View, Create, Edit, Delete | p.2 (Sec 3), p.4 (Rule 9) |
| ROL-01 | FEA-27 | View, Edit | p.2 (Sec 3), p.6 (Sec 7) |
| ROL-01 | FEA-28 | View | p.2 (Sec 3), p.6 (Sec 7) |
| ROL-02 | FEA-01 | View, Create, Edit | p.2 (Sec 3), p.6 (Sec 7) |
| ROL-02 | FEA-07 | View, Approve | p.2 (Sec 2 & 3), p.6 (Sec 7) |
| ROL-02 | FEA-20 | View, Create, Edit | p.2 (Sec 3), p.6 (Sec 7) |
| ROL-02 | FEA-27 | View, Edit | p.2 (Sec 3), p.6 (Sec 7) |
| ROL-02 | FEA-28 | View | p.2 (Sec 3), p.6 (Sec 7) |
| ROL-03 | FEA-08 | View, Create, Edit, Delete | p.2 (Sec 3), p.3 (Sec 4), p.6 (Sec 7) |
| ROL-03 | FEA-21 | View, Create, Edit, Delete | p.3 (Sec 4), p.4 (Rule 9) |
| ROL-03 | FEA-22 | View, Create, Edit | p.3 (Sec 4), p.6 (Sec 7) |
| ROL-03 | FEA-23 | View, Create | p.3 (Sec 4), p.6 (Sec 7) |
| ROL-03 | FEA-24 | View | p.3 (Sec 4), p.6 (Sec 7) |
| ROL-04 | FEA-02 | Create | p.2 (Sec 2 & 3) |
| ROL-04 | FEA-11 | View | p.2 (Sec 2 & 3) |
| ROL-04 | FEA-27 | View | p.2 (Sec 2 & 3) |
| ROL-05 | FEA-02 | Create, Edit | p.2 (Sec 2) |
| ROL-05 | FEA-03 | View, Create, Edit, Delete | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-05 | FEA-04 | View, Create, Edit, Delete | p.2 (Sec 2), p.3 (Sec 4 Tier 2) |
| ROL-05 | FEA-05 | View, Create, Edit | p.2 (Sec 2), p.3 (Sec 4 Tier 2) |
| ROL-05 | FEA-06 | View | p.3 (Sec 4 Tier 2) |
| ROL-05 | FEA-11 | View, Create | p.2 (Sec 2) |
| ROL-05 | FEA-13 | View, Create, Edit | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-05 | FEA-14 | View, Create | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-05 | FEA-15 | View | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-05 | FEA-19 | View, Create, Delete | p.2 (Sec 2 & 3) |
| ROL-05 | FEA-25 | View, Create, Edit | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-05 | FEA-26 | View, Create, Edit | p.3 (Sec 4 Tier 2) |
| ROL-05 | FEA-27 | View, Create | p.2 (Sec 2), p.3 (Sec 4 Tier 2) |
| ROL-06 | FEA-07 | View, Create, Edit | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-06 | FEA-08 | View, Edit | p.2 (Sec 3), p.3 (Sec 4) |
| ROL-06 | FEA-09 | View, Create, Edit | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-06 | FEA-10 | View, Create, Edit, Delete | p.2 (Sec 2) |
| ROL-06 | FEA-11 | View, Edit, Approve | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-06 | FEA-12 | View, Create, Edit, Delete | p.3 (Sec 4 Tier 1 & 2) |
| ROL-06 | FEA-14 | View, Create, Edit, Approve | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-06 | FEA-15 | View, Create | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-06 | FEA-16 | View, Create, Delete | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-06 | FEA-17 | View, Create | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-06 | FEA-18 | View, Approve | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-06 | FEA-19 | View, Create, Delete | p.2 (Sec 2) |
| ROL-06 | FEA-22 | View, Create, Edit | p.3 (Sec 4) |
| ROL-06 | FEA-23 | View, Create | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-06 | FEA-24 | View, Create | p.3 (Sec 4) |
| ROL-06 | FEA-25 | View, Create, Edit | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-06 | FEA-27 | View, Create | p.2 (Sec 2) |
| ROL-07 | FEA-03 | View | p.2 (Sec 2 & 3) |
| ROL-07 | FEA-09 | View, Edit | p.2 (Sec 3) |
| ROL-07 | FEA-11 | View, Edit | p.2 (Sec 3), p.3 (Sec 4) |
| ROL-07 | FEA-12 | View, Create, Edit, Delete | p.3 (Sec 4 Tier 1 & 2) |
| ROL-07 | FEA-17 | View, Create | p.2 (Sec 2) |
| ROL-07 | FEA-19 | View, Create | p.2 (Sec 2) |
| ROL-07 | FEA-24 | View, Create | p.3 (Sec 4) |
| ROL-07 | FEA-25 | View, Create, Edit | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-08 | FEA-03 | View | p.2 (Sec 2 & 3) |
| ROL-08 | FEA-09 | View | p.2 (Sec 3) |
| ROL-08 | FEA-12 | View, Create | p.3 (Sec 4) |
| ROL-08 | FEA-18 | View, Create | p.2 (Sec 2 & 3) |
| ROL-08 | FEA-25 | View, Create, Edit | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-09 | FEA-11 | View | p.2 (Sec 3) |

### 3.3 Workflows (F3)

#### Workflows (F3.1, F3.2, F3.6)

| ID | Workflow | Trigger | End state | Status | Source | Note |
|---|---|---|---|---|---|---|
| WF-01 | Candidate onboarding and profile building | Candidate initiates registration | Candidate profile, resume, and self-assessment stored | STATED | p.2 (Sec 2) | NOT APPLICABLE |
| WF-02 | Job search, application and hiring pipeline | Candidate searches for a job | Application reaches joined or rejected stage | STATED | p.2 (Sec 2), p.3 (Sec 4) | NOT APPLICABLE |
| WF-03 | Employer onboarding and job posting | Employer initiates registration | Verified employer has published job requirement with optional questionnaire | STATED | p.2 (Sec 2) | NOT APPLICABLE |
| WF-04 | Gig request, application and external fulfilment handoff | Employer/requester posts a gig request | Gig completed, earnings reconciled externally, and gig worker rated | STATED | p.2 (Sec 2), p.5 (Sec 6) | NOT APPLICABLE |
| WF-05 | Candidate sourcing and bulk outreach | Employer or recruiter initiates sourcing | Outreach batch dispatched and delivery statuses recorded | STATED | p.2 (Sec 2), p.9 (B37) | NOT APPLICABLE |
| WF-06 | Consultant sourcing request | Consultant selects job open to consultants | Employer accepts or declines sourcing request | STATED | p.2 (Sec 2 & 3) | NOT APPLICABLE |
| WF-07 | User blocking | User submits a block entry | Blocked party can no longer view the blocker's candidate profile | STATED | p.2 (Sec 2 & 3) | NOT APPLICABLE |
| WF-08 | Wallet recharge and credit consumption | Employer or Account Admin triggers recharge or credit-gated action | Wallet ledger updated and action/download recorded | STATED | p.2 (Sec 2), p.3 (Sec 4), p.4 (Rule 10) | NOT APPLICABLE |
| WF-09 | Notifications and job alerts | Triggering event occurs or job alert matches | Notification delivered via provider and delivery status stored | STATED | p.2 (Sec 2), p.5 (Sec 6) | NOT APPLICABLE |
| WF-10 | Support ticket and FAQ handling | User browses FAQ or submits support ticket | Support ticket logged and updated | STATED | p.2 (Sec 2), p.3 (Sec 4 Tier 2) | NOT APPLICABLE |
| WF-11 | User login and device-limit check | User attempts to sign in on a device | Active session created, or login blocked and audited | STATED | p.4 (Rule 9), p.9 (B45) | NOT APPLICABLE |

#### Steps (F3.3, F3.4, F3.5)

| Step | Action | Actor | Feature | Decision | Exception | Source |
|---|---|---|---|---|---|---|
| WF-01.1 | Register account, create credential and consent record | ACT-04 | FEA-02 | NOT APPLICABLE | Duplicate lowercase email rejected by unique constraint | p.2 (Sec 2), p.4 (Rule 3) |
| WF-01.2 | Build candidate profile, education, work experience, skills, languages and projects | ACT-05 | FEA-03 | NOT APPLICABLE | Missing required fields rejected; no sentinel values allowed | p.2 (Sec 2), p.4 (Rule 5) |
| WF-01.3 | Create resume version from template | ACT-05 | FEA-04 | NOT APPLICABLE | NOT STATED | p.2 (Sec 2), p.3 (Sec 4 Tier 2) |
| WF-01.4 | Complete self-assessment | ACT-05 | FEA-05 | NOT APPLICABLE | NOT STATED | p.2 (Sec 2), p.3 (Sec 4 Tier 2) |
| WF-02.1 | Search published job requirements | ACT-05 | FEA-11 | NOT APPLICABLE | NOT STATED | p.2 (Sec 2) |
| WF-02.2 | Submit job application | ACT-05 | FEA-11 | NOT APPLICABLE | NOT STATED | p.2 (Sec 2), p.3 (Sec 4) |
| WF-02.3 | Advance application through pipeline (applied, shortlisted, interviewed, offered, joined, rejected) | ACT-06 | FEA-11 | If offered and accepted -> joined; else -> rejected | Unauthorised role/company change blocked and audited | p.2 (Sec 3), p.3 (Sec 4) |
| WF-03.1 | Register employer/client organisation with tax/registration IDs | ACT-06 | FEA-07 | NOT APPLICABLE | Invalid tax/registration identifier format rejected | p.2 (Sec 2), p.4 (Rule 3) |
| WF-03.2 | Verify organisation via external company registration and tax verification | ACT-12 | FEA-07 | If verified -> allow publishing; else -> remain unverified | External system downtime handled per participant failure-behaviour design | p.5 (Sec 6) |
| WF-03.3 | Post job requirement with positions, salary range, and consultant openness | ACT-06 | FEA-09 | NOT APPLICABLE | Min salary > max salary rejected by check constraint | p.2 (Sec 2), p.4 (Rule 2) |
| WF-03.4 | Attach questionnaire to job requirement | ACT-06 | FEA-10 | NOT APPLICABLE | NOT STATED | p.2 (Sec 2) |
| WF-04.1 | Post gig request with start/end window and fixed or rate-based price | ACT-06 | FEA-14 | NOT APPLICABLE | End date earlier than start date rejected by check constraint | p.2 (Sec 2), p.4 (Rule 2 & 3) |
| WF-04.2 | Apply to gig request using separate gig worker profile | ACT-05 | FEA-14 | NOT APPLICABLE | Overlapping gig assignment windows rejected for same gig worker | p.2 (Sec 2), p.8 (B35) |
| WF-04.3 | Accept or reject gig application (one-way; no two-way bidding) | ACT-06 | FEA-14 | If accepted -> hand off; if rejected -> end | NOT STATED | p.2 (Sec 2) |
| WF-04.4 | Reconcile external fulfilment handoff reference and earnings figures | ACT-13 | FEA-15 | NOT APPLICABLE | External system downtime handled per boundary decision | p.2 (Sec 2), p.5 (Sec 6) |
| WF-04.5 | Rate completed gig | ACT-06 | FEA-15 | NOT APPLICABLE | NOT STATED | p.2 (Sec 2) |
| WF-05.1 | Search and shortlist candidate profiles (excluding blocked candidates) | ACT-07 | FEA-12 | NOT APPLICABLE | Blocked candidate excluded from visibility | p.2 (Sec 3), p.3 (Sec 4) |
| WF-05.2 | Create bulk outreach batch and recipient records | ACT-07 | FEA-17 | NOT APPLICABLE | Credit deduction enforced when applicable | p.2 (Sec 2), p.9 (B37) |
| WF-06.1 | Request to source for a job requirement marked open to consultants | ACT-08 | FEA-18 | If job open to consultants -> submit request; else -> deny | Access/DB layer rejects action on non-open job requirements | p.2 (Sec 3), p.9 (B46) |
| WF-06.2 | Accept or decline consultant sourcing request | ACT-06 | FEA-18 | If accepted -> consultant sources; if declined -> closed | NOT STATED | p.2 (Sec 2) |
| WF-07.1 | Create blocking entry against employer, recruiter, consultant, or company | ACT-05 | FEA-19 | NOT APPLICABLE | Query filter enforces blocker invisibility to blocked party | p.2 (Sec 2 & 3), p.10 (B59) |
| WF-08.1 | Initiate wallet recharge via external payment gateway | ACT-03 | FEA-23 | NOT APPLICABLE | Duplicate events prevented by idempotency; no card/bank data stored | p.2 (Sec 2), p.5 (Sec 6) |
| WF-08.2 | Record append-only wallet ledger entry for recharge or credit consumption | ACT-10 | FEA-23 | If credit-gated profile download -> record download history | Corrections written as new reversing/adjusting entries, never updates | p.3 (Sec 4), p.4 (Rule 10) |
| WF-09.1 | Dispatch notification via external messaging provider respecting user preferences | ACT-15 | FEA-25 | NOT APPLICABLE | Message body not retained longer than required for audit | p.2 (Sec 2), p.5 (Sec 6) |
| WF-10.1 | View FAQ or submit support ticket | ACT-05 | FEA-27 | NOT APPLICABLE | NOT STATED | p.2 (Sec 2), p.3 (Sec 4 Tier 2) |
| WF-11.1 | Verify active session count against licence max devices per user at login | ACT-05 | FEA-21 | If active sessions < limit -> create session; else -> deny login | Exceeded attempt recorded in append-only audit trail | p.4 (Rule 2 & 9), p.9 (B45) |

### 3.4 Business requirements and rules (F4)

#### Business requirements (F4.1, F4.2)

| ID | Business requirement | Success measure | Status | Source | Note |
|---|---|---|---|---|---|
| BRQ-01 | Unify job requirements, candidate profiles, and applications from multiple legacy systems into a single database design | NOT STATED | STATED | p.2 (Sec 1) | Source states goal of single pipeline view but gives no numeric consolidation measure (logged in Sec 6). |
| BRQ-02 | Support transactional workflows and analytics at full scale | 10 million candidate profiles, 1 million job requirements, and 100 million applications | STATED | p.2 (Sec 1), p.5 (Sec 6) | Laptop-scale seed is 1 million candidate profiles, 100,000 job requirements, and 5 million applications. |
| BRQ-03 | Improve candidate retention on platform channels | NOT STATED | STATED | p.2 (Sec 1 Problem Statement) | Source states retention is low with no numeric target (logged in Sec 6). |
| BRQ-04 | Support all 8 in-scope job categories with gig and project-based work as the primary revenue category | 8 job categories modelled | STATED | p.2 (Sec 2) | NOT APPLICABLE |
| BRQ-05 | Exceed candidate and employer profile data coverage of three competitor job platforms (Naukri, Monster, LinkedIn) | Data coverage exceeds all 3 competitors in domains that matter to this platform | STATED | p.3 (Sec 4) | NOT APPLICABLE |
| BRQ-06 | Enforce licensing, device limits, and append-only financial/audit integrity | 0 overlapping subscription periods per licence; 0 unaudited sensitive actions or exceeded device limits | INFERRED | p.4 (Rule 9 & 10) | Quantified from mandatory "must not" constraints in Section 5. |

#### Business rules (F4.3 to F4.6)

| ID | Business rule | Condition | Outcome | Rule exception | Status | Source | Note |
|---|---|---|---|---|---|---|---|
| BR-01 | Privilege enforcement outside UI | Any privileged action | Must be enforced in the database or access layer, not only in the interface | NOT APPLICABLE | STATED | p.2 (Sec 3) | NOT APPLICABLE |
| BR-02 | Recruiter company isolation | Recruiter views or acts on a job requirement | May only see and act on job requirements assigned to their own company | NOT APPLICABLE | STATED | p.2 (Sec 3) | NOT APPLICABLE |
| BR-03 | Consultant job openness restriction | Consultant views or works on a job requirement | May only work on job requirements marked open to consultants | NOT APPLICABLE | STATED | p.2 (Sec 3), p.9 (B46) | NOT APPLICABLE |
| BR-04 | Candidate blocking visibility | Candidate blocks an employer, recruiter, or consultant | Blocked party must not see that candidate | NOT APPLICABLE | STATED | p.2 (Sec 3), p.10 (B59) | NOT APPLICABLE |
| BR-05 | Recruiter cannot register candidates | Recruiter interacts with a candidate | Recruiter cannot register candidates on a candidate's behalf; may only contact candidates | NOT APPLICABLE | STATED | p.2 (Sec 3) | NOT APPLICABLE |
| BR-06 | Mandatory audit trail for sensitive actions | Any sensitive action occurs | Recorded in an append-only audit trail; application users cannot update or delete | NOT APPLICABLE | STATED | p.2 (Sec 3), p.4 (Rule 4) | NOT APPLICABLE |
| BR-07 | One-way gig application | Gig request is posted | Gig workers apply; requester accepts or rejects; bids do not flow in both directions | NOT APPLICABLE | STATED | p.2 (Sec 2) | NOT APPLICABLE |
| BR-08 | Separate gig worker profile | Worker participates in gig marketplace | Gig workers have a separate profile from permanent and temporary candidates | NOT APPLICABLE | STATED | p.2 (Sec 2) | NOT APPLICABLE |
| BR-09 | Non-overlapping gig windows | Gig worker is assigned to gig requests | Gig windows cannot overlap for the same gig worker | NOT APPLICABLE | STATED | p.8 (B35) | NOT APPLICABLE |
| BR-10 | External gig fulfilment boundary | Gig application is accepted | Fulfilment happens in external system; platform only stores handoff reference, reconciled status, and external earnings references | NOT APPLICABLE | STATED | p.2 (Sec 2), p.5 (Sec 6) | NOT APPLICABLE |
| BR-11 | Date range validity | Any entity with start and end date/window | End date must not be earlier than start date (database check constraint) | NOT APPLICABLE | STATED | p.4 (Rule 2 & 3) | NOT APPLICABLE |
| BR-12 | Salary range validity | Job requirement has minimum and maximum salary | Minimum salary must not exceed maximum salary | NOT APPLICABLE | STATED | p.4 (Rule 2) | NOT APPLICABLE |
| BR-13 | Licence positive limits | Every subscription licence record | Maximum users and maximum devices per user must be explicit positive integers (check constraint) | NOT APPLICABLE | STATED | p.4 (Rule 9) | NOT APPLICABLE |
| BR-14 | Active session device limit | User logs in on a device | Active session count cannot exceed devices allowed by licence; exceeded attempt is audited | Expired or revoked sessions are not counted against the limit | STATED | p.4 (Rule 2 & 9), p.9 (B45) | NOT APPLICABLE |
| BR-15 | Append-only financial and wallet ledgers | Correction to payment or wallet ledger | Recorded as a new entry referencing the original; never updated | NOT APPLICABLE | STATED | p.4 (Rule 10), p.9 (B47) | NOT APPLICABLE |
| BR-16 | Non-overlapping subscription periods | Subscription periods recorded for the same licence | Subscription periods must not overlap (enforced by constraint or exclusion rule where supported) | NOT APPLICABLE | STATED | p.4 (Rule 10), p.9 (B47) | NOT APPLICABLE |
| BR-17 | Append-only download and view history | Recruiter or employer views or downloads a candidate profile | Append-only record with actor, subject, timestamp, and credit deduction where applicable | NOT APPLICABLE | STATED | p.3 (Sec 4), p.4 (Rule 10) | NOT APPLICABLE |
| BR-18 | No sentinel values for missing data | Data value is missing or not applicable | "Unknown" and "not applicable" stored differently; zero, "NA", or empty string must not mean missing | NOT APPLICABLE | STATED | p.4 (Rule 5) | NOT APPLICABLE |
| BR-19 | No card, bank, or raw national ID storage | External payment or identity verification | Do not store card/bank data or raw national identity numbers in clear text; store tokens/references only | NOT APPLICABLE | STATED | p.5 (Sec 6) | NOT APPLICABLE |

### 3.5 Data entities (F5)

#### Entities (F5.1, F5.2, F5.4, F5.5, F5.6)

| ID | Entity | Key attributes | Stages | Data source | Sensitivity | Status | Source | Note |
|---|---|---|---|---|---|---|---|---|
| ENT-01 | User | id, email, status, created_at, updated_at | Active, Inactive, Blocked INFERRED | User entry | Personal | STATED | p.3 (Sec 4), p.6 (Sec 7), p.8 (B24) | Stages inferred. |
| ENT-02 | Credential | id, user_id, password_hash | NOT APPLICABLE | User entry | Sensitive | STATED | p.3 (Sec 4), p.4 (Rule 6), p.10 (B50, B56, B59) | NOT APPLICABLE |
| ENT-03 | Role and Permission | id, role_name, permission_code | NOT APPLICABLE | User entry | Internal | STATED | p.3 (Sec 4), p.6 (Sec 7), p.8 (B24, B27) | NOT APPLICABLE |
| ENT-04 | Consent Record | id, user_id, purpose, status, timestamp | Granted, Withdrawn INFERRED | User entry | Personal | STATED | p.3 (Sec 4), p.10 (B50) | Stages inferred. |
| ENT-05 | Candidate Profile | id, user_id, personal_details, contact_details, education, work_experience, skills, languages, projects | NOT STATED | User entry | Personal | STATED | p.3 (Sec 4), p.6 (Sec 7) | Candidate profile lifecycle stages not stated (logged in Sec 6). |
| ENT-06 | Resume Version and Template | id, candidate_profile_id, template_id, body, language | NOT APPLICABLE | User entry | Personal | STATED | p.3 (Sec 4 Tier 2), p.6 (Sec 7) | NOT APPLICABLE |
| ENT-07 | Assessment and Course Enrolment | id, candidate_profile_id, score, course_id | NOT APPLICABLE | User entry | Personal | STATED | p.2 (Sec 2), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | NOT APPLICABLE |
| ENT-08 | Profile Completion Score | id, candidate_profile_id, score | NOT APPLICABLE | Calculated | Internal | STATED | p.3 (Sec 4 Tier 2), p.6 (Sec 7) | NOT APPLICABLE |
| ENT-09 | Employer / Client Organisation | id, parent_org_id, name, locations, tax_registration_id, country_code, verification_status | Unverified, Verified INFERRED | User entry | Sensitive | STATED | p.3 (Sec 4), p.4 (Rule 3 & 6), p.6 (Sec 7) | Contains tax/registration IDs (Sensitive); stages inferred. |
| ENT-10 | Account and Account Administrator | id, organisation_id, account_status, admin_user_id | Active, Suspended, Closed INFERRED | User entry | Internal | STATED | p.3 (Sec 4), p.6 (Sec 7) | Stages inferred. |
| ENT-11 | Recruiter Mapping | id, recruiter_user_id, organisation_id, effective_start, effective_end | NOT APPLICABLE | User entry | Internal | STATED | p.3 (Sec 4), p.6 (Sec 7), p.8 (B34) | NOT APPLICABLE |
| ENT-12 | Job Requirement | id, organisation_id, job_category, positions, requirements, publish_state, status, consultant_open, salary_min, salary_max, currency_code | Draft, Published, Closed INFERRED | User entry | Public | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Stages inferred. |
| ENT-13 | Questionnaire | id, job_requirement_id, questions | NOT APPLICABLE | User entry | Internal | STATED | p.2 (Sec 2), p.6 (Sec 7) | NOT APPLICABLE |
| ENT-14 | Job Application | id, job_requirement_id, candidate_profile_id, status | Applied, Shortlisted, Interviewed, Offered, Joined, Rejected | User entry | Personal | STATED | p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| ENT-15 | Shortlist and Bookmark | id, actor_user_id, candidate_profile_id, job_requirement_id, created_at | NOT APPLICABLE | User entry | Internal | STATED | p.3 (Sec 4 Tier 1 & 2), p.6 (Sec 7) | NOT APPLICABLE |
| ENT-16 | Gig Worker Profile | id, user_id, availability, service_offerings, charge_rate, currency_code, projects | NOT APPLICABLE | User entry | Personal | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| ENT-17 | Gig Request | id, requester_id, start_date, end_date, pricing_type, price_amount, currency_code, status | Open, Assigned, Completed, Cancelled INFERRED | User entry | Public | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Stages inferred. |
| ENT-18 | Gig Application | id, gig_request_id, gig_worker_profile_id, status | Applied, Accepted, Rejected | User entry | Personal | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| ENT-19 | Gig Assignment and Handoff | id, gig_application_id, handoff_reference, reconciled_status, estimated_earnings, total_earnings, projected_earnings, currency_code | Handed off, In progress, Completed INFERRED | External system | Sensitive | STATED | p.2 (Sec 2), p.3 (Sec 4), p.5 (Sec 6) | Earnings references marked Sensitive; stages inferred. |
| ENT-20 | Gig Worker List and Rating | id, requester_id, gig_worker_profile_id, list_type, rating | Favourite, Blacklisted | User entry | Internal | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| ENT-21 | Sourcing Request | id, job_requirement_id, consultant_user_id, decision_status | Requested, Accepted, Declined | User entry | Internal | STATED | p.2 (Sec 2), p.3 (Sec 4), p.9 (B37) | NOT APPLICABLE |
| ENT-22 | Outreach Batch and Recipient | id, actor_user_id, batch_id, recipient_candidate_id, status | NOT APPLICABLE | User entry | Personal | STATED | p.2 (Sec 2), p.6 (Sec 7), p.9 (B37) | NOT APPLICABLE |
| ENT-23 | Blocking List | id, blocker_user_id, blocked_party_id, blocked_type | Active, Removed INFERRED | User entry | Personal | STATED | p.2 (Sec 2 & 3), p.3 (Sec 4 Tier 2), p.10 (B50, B59) | Stages inferred. |
| ENT-24 | Licence and Seat | id, account_id, max_users, max_devices_per_user, allocated_user_id | NOT APPLICABLE | User entry | Internal | STATED | p.3 (Sec 4), p.4 (Rule 9), p.9 (B36) | NOT APPLICABLE |
| ENT-25 | Device and Session | id, user_id, device_identifier, start_time, last_activity_time, end_time, status | Active, Expired, Revoked | User entry | Personal | STATED | p.3 (Sec 4), p.4 (Rule 9), p.9 (B36) | NOT APPLICABLE |
| ENT-26 | Plan and Subscription Period | id, licence_id, plan_id, entitlements, start_date, end_date, renewal_status | Active, Renewed, Cancelled | User entry | Internal | STATED | p.3 (Sec 4), p.4 (Rule 10), p.9 (B38) | NOT APPLICABLE |
| ENT-27 | Wallet and Ledger | id, account_id, balance, entry_type, amount, currency_code, original_entry_id, reference_reason | NOT APPLICABLE | Calculated | Sensitive | STATED | p.2 (Sec 2), p.3 (Sec 4), p.4 (Rule 6 & 10) | NOT APPLICABLE |
| ENT-28 | Payment Order, Invoice and Refund | id, subscription_period_id, gateway_reference, amount, currency_code, status, invoice_ref, refund_ref | Pending, Paid, Refunded, Failed INFERRED | External system | Sensitive | STATED | p.3 (Sec 4), p.4 (Rule 6 & 10), p.5 (Sec 6) | Stages inferred. |
| ENT-29 | Profile Download History | id, actor_user_id, candidate_profile_id, downloaded_at, wallet_ledger_id | NOT APPLICABLE | User entry | Personal | STATED | p.3 (Sec 4), p.4 (Rule 10), p.9 (B38) | NOT APPLICABLE |
| ENT-30 | Profile View History | id, actor_user_id, candidate_profile_id, viewed_at | NOT APPLICABLE | User entry | Personal | STATED | p.3 (Sec 4 Tier 2), p.4 (Rule 10), p.6 (Sec 7) | NOT APPLICABLE |
| ENT-31 | Audit Trail and Error Log | id, actor_user_id, action, target_entity, timestamp, error_details | NOT APPLICABLE | Calculated | Internal | STATED | p.2 (Sec 3), p.3 (Sec 4), p.4 (Rule 4) | NOT APPLICABLE |
| ENT-32 | Master Data and Translation Key | id, lookup_type, code, display_name, language_code, active_flag, sort_order, latitude, longitude | NOT APPLICABLE | User entry | Public | STATED | p.3 (Sec 4), p.4 (Rule 3 & 7), p.6 (Sec 7) | NOT APPLICABLE |
| ENT-33 | Preferences | id, user_id, notification_pref, job_alert_pref, language_pref, privacy_setting | NOT APPLICABLE | User entry | Personal | STATED | p.3 (Sec 4), p.6 (Sec 7), p.10 (B48) | NOT APPLICABLE |
| ENT-34 | Notification Delivery | id, user_id, provider_ref, delivery_status, timestamp | Sent, Delivered, Failed INFERRED | External system | Internal | STATED | p.5 (Sec 6), p.6 (Sec 7), p.10 (B48) | Stages inferred. |
| ENT-35 | Community Post, Reaction and Referral | id, user_id, post_body, reaction_type, referral_event | NOT APPLICABLE | User entry | Public | STATED | p.3 (Sec 4 Tier 2), p.6 (Sec 7), p.10 (B48) | NOT APPLICABLE |
| ENT-36 | Support Ticket and FAQ | id, user_id, subject, status, faq_question, faq_answer | Open, Closed INFERRED | User entry | Internal | STATED | p.2 (Sec 2), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Stages inferred. |
| ENT-37 | Candidate Activity and Search History | id, candidate_profile_id, event_type, search_query, timestamp | NOT APPLICABLE | User entry | Personal | STATED | p.3 (Sec 4 Tier 2), p.6 (Sec 7) | NOT APPLICABLE |
| ENT-38 | Analytics Star Schema | id, dimension_keys, metric_values, refresh_date | NOT APPLICABLE | Calculated | Internal | STATED | p.6 (Sec 7), p.10 (B49, B55, B58) | NOT APPLICABLE |

#### Relationships (F5.3)

| From | Relationship | To | Source |
|---|---|---|---|
| ENT-01 | One to many | ENT-02 | p.10 (B53) |
| ENT-01 | Many to many | ENT-03 | p.8 (B27) |
| ENT-01 | One to many | ENT-04 | p.10 (B53) |
| ENT-01 | One to one | ENT-05 | p.3 (Sec 4), p.6 (Sec 7) |
| ENT-05 | One to many | ENT-06 | p.3 (Sec 4 Tier 2) |
| ENT-05 | One to many | ENT-07 | p.3 (Sec 4 Tier 2) |
| ENT-05 | One to one | ENT-08 | p.3 (Sec 4 Tier 2) |
| ENT-09 | One to many | ENT-10 | p.3 (Sec 4), p.6 (Sec 7) |
| ENT-09 | One to many | ENT-11 | p.8 (B28) |
| ENT-09 | One to many | ENT-12 | p.3 (Sec 4), p.6 (Sec 7) |
| ENT-12 | One to many | ENT-13 | p.2 (Sec 2), p.6 (Sec 7) |
| ENT-12 | One to many | ENT-14 | p.3 (Sec 4), p.6 (Sec 7) |
| ENT-05 | One to many | ENT-14 | p.3 (Sec 4), p.6 (Sec 7) |
| ENT-05 | One to many | ENT-15 | p.3 (Sec 4 Tier 1 & 2) |
| ENT-01 | One to one | ENT-16 | p.2 (Sec 2), p.3 (Sec 4) |
| ENT-17 | One to many | ENT-18 | p.2 (Sec 2), p.3 (Sec 4) |
| ENT-16 | One to many | ENT-18 | p.2 (Sec 2), p.3 (Sec 4) |
| ENT-18 | One to one | ENT-19 | p.2 (Sec 2), p.8 (B29) |
| ENT-16 | One to many | ENT-20 | p.2 (Sec 2), p.3 (Sec 4) |
| ENT-12 | One to many | ENT-21 | p.9 (B40) |
| ENT-01 | One to many | ENT-22 | p.9 (B40) |
| ENT-01 | One to many | ENT-23 | p.10 (B53) |
| ENT-10 | One to many | ENT-24 | p.3 (Sec 4), p.9 (B39) |
| ENT-01 | One to many | ENT-25 | p.9 (B39) |
| ENT-24 | One to many | ENT-26 | p.9 (B41) |
| ENT-26 | One to many | ENT-28 | p.9 (B41) |
| ENT-10 | One to many | ENT-27 | p.9 (B41) |
| ENT-27 | One to one | ENT-29 | p.4 (Rule 10) |
| ENT-05 | One to many | ENT-30 | p.3 (Sec 4 Tier 2) |
| ENT-01 | One to many | ENT-31 | p.10 (B53) |
| ENT-01 | One to one | ENT-33 | p.10 (B51) |
| ENT-01 | One to many | ENT-34 | p.10 (B51) |
| ENT-01 | One to many | ENT-35 | p.10 (B51) |
| ENT-01 | One to many | ENT-36 | p.3 (Sec 4 Tier 2), p.6 (Sec 7) |
| ENT-05 | One to many | ENT-37 | p.3 (Sec 4 Tier 2) |
| ENT-14 | One to many | ENT-38 | p.6 (Sec 7), p.10 (B52) |

## 4. Non-functional requirements

### 4.1 Scalability (N1)

| ID | Sub-parameter | Target and unit | Applies to | Status | Source | Note |
|---|---|---|---|---|---|---|
| NFR-SCA-01 | N1.1 Total users | 10 million candidate profiles (full-scale target); 1 million candidate profiles (laptop-scale seed). Non-candidate user counts NOT STATED. | Whole system | STATED | p.2 (Sec 1), p.5 (Sec 6) | Candidate profile scale is stated; non-candidate user totals are missing (logged in Sec 6). |
| NFR-SCA-02 | N1.2 Peak users | NOT STATED | Whole system | NOT STATED | NOT STATED | Logged in Sec 6. |
| NFR-SCA-03 | N1.3 Data volume | Full-scale target: 10 million candidate profiles, 1 million job requirements, 100 million applications. Laptop-scale seed: 1 million candidate profiles, 100,000 job requirements, 5 million applications. | Whole system | STATED | p.5 (Sec 6), p.11 (B60, B61) | NOT APPLICABLE |
| NFR-SCA-04 | N1.4 Growth | NOT STATED | Whole system | NOT STATED | NOT STATED | Logged in Sec 6. |
| NFR-SCA-05 | N1.5 Response time | NOT STATED | Whole system | NOT STATED | p.11 (B70) | B70 references measuring p50, p95, p99 latency using Section 10, which is missing from the PDF (logged in Sec 6). |
| NFR-SCA-06 | N1.6 Availability | NOT STATED | Whole system | NOT STATED | NOT STATED | Logged in Sec 6. |

### 4.2 Compliance (N2)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
|---|---|---|---|---|---|---|
| NFR-CMP-01 | N2.1 Law or standard | NOT STATED | Whole system | NOT STATED | NOT STATED | No specific named law, regulation, or compliance standard is stated in the PDF (logged in Sec 6). |
| NFR-CMP-02 | N2.2 Obligation | Do not store card/bank data or raw national identity numbers in clear text (tokens/references only); record consent records; support candidate deletion on request and on inactivity. | Whole system | STATED | p.3 (Sec 4), p.4 (Rule 4), p.5 (Sec 6) | NOT APPLICABLE |
| NFR-CMP-03 | N2.3 Consent | Consent records stored per user; purpose and withdrawal mechanism NOT STATED. | Whole system | STATED | p.3 (Sec 4), p.10 (B50) | Purpose and withdrawal workflow not specified (logged in Sec 6). |
| NFR-CMP-04 | N2.4 Data retention | NOT STATED | Whole system | NOT STATED | p.4 (Rule 4) | Rule requires defining retention durations per entity (deletion on request/inactivity), but source gives no months/years (logged in Sec 6). |
| NFR-CMP-05 | N2.5 Data location | NOT STATED | Whole system | NOT STATED | NOT STATED | Logged in Sec 6. |
| NFR-CMP-06 | N2.6 Audit evidence | Append-only audit trail of sensitive actions, device/session limit violations and revocations, external boundary exchange audits, and rule compliance check table. | Whole system | STATED | p.2 (Sec 3), p.4 (Rule 4, 9 & Compliance check), p.5 (Sec 6) | NOT APPLICABLE |

### 4.3 Security (N3)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
|---|---|---|---|---|---|---|
| NFR-SEC-01 | N3.1 Sign-in | Password | Whole system | STATED | p.3 (Sec 4), p.11 (B78) | Password hashing referenced in threat model (B78). OTP, SSO, MFA not stated. |
| NFR-SEC-02 | N3.2 Access control | By role | Whole system | STATED | p.2 (Sec 3), p.8 (B33), p.11 (B78) | Enforced in DB or access layer, plus company/consultant/blocking data rules. |
| NFR-SEC-03 | N3.3 Encryption | Sensitive data requires encryption, tokenisation, or masking. In-transit vs at-rest NOT STATED. | Whole system | STATED | p.4 (Rule 6), p.11 (B75–B77) | Exact scope (in transit, at rest, or both) not stated (logged in Sec 6). |
| NFR-SEC-04 | N3.4 Audit log | Every sensitive action, attempts to exceed device limit, revoking a device or session, and external boundary exchanges (append-only). | Whole system | STATED | p.2 (Sec 3), p.4 (Rule 4 & 9), p.5 (Sec 6) | NOT APPLICABLE |
| NFR-SEC-05 | N3.5 Threat protection | Threat model covering role-based access, audit trail, password hashing, and session controls; test that users cannot read or change data outside their role. | Whole system | STATED | p.11 (B78, B79) | NOT APPLICABLE |
| NFR-SEC-06 | N3.6 Backup and recovery | NOT STATED | Whole system | NOT STATED | p.11 (B80) | B80 references measuring restore against RTO in missing Section 10; RPO is not mentioned (logged in Sec 6). |

### 4.4 User experience (N4)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
|---|---|---|---|---|---|---|
| NFR-UX-01 | N4.1 Devices | NOT STATED | Whole system | NOT STATED | NOT STATED | UI is out of scope (p.2); device types not stated (logged in Sec 6). |
| NFR-UX-02 | N4.2 Accessibility | NOT STATED | Whole system | NOT STATED | NOT STATED | Logged in Sec 6. |
| NFR-UX-03 | N4.3 Languages | Multilingual UI data support (UTF-8 end to end; UI strings by key with translations per language and fallback to default language). Specific language list NOT STATED. | Whole system | STATED | p.2 (Sec 1 Scope), p.4 (Rule 7), p.6 (Sec 7) | Specific supported language names not stated (logged in Sec 6). |
| NFR-UX-04 | N4.4 Ease of use | NOT STATED | Whole system | NOT STATED | NOT STATED | Logged in Sec 6. |
| NFR-UX-05 | N4.5 Notifications | Email, SMS, and messaging app notifications with notification preferences, job alert preferences, and delivery status. | Whole system | STATED | p.2 (Sec 2), p.3 (Sec 4), p.5 (Sec 6) | NOT APPLICABLE |
| NFR-UX-06 | N4.6 Error help | NOT STATED | Whole system | NOT STATED | NOT STATED | System errors are logged (p.3 Sec 4), but user-facing error help is not stated (logged in Sec 6). |

### 4.5 Multi-tenancy (N5)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
|---|---|---|---|---|---|---|
| NFR-MT-01 | N5.1 Tenancy needed | Yes | Whole system | INFERRED | p.2 (Sec 3), p.3 (Sec 4), p.4 (Rule 9), p.6 (Sec 7) | Multiple employer/client organisations with isolated recruiter visibility, separate accounts, and per-licence seats indicate multi-tenant behaviour, though "tenant" is not used explicitly. |
| NFR-MT-02 | N5.2 Tenant | Employer / client organisation (account) | Whole system | INFERRED | p.2 (Sec 3), p.3 (Sec 4), p.6 (Sec 7) | Inferred from recruiter isolation per company and account/organisation hierarchy. |
| NFR-MT-03 | N5.3 Data separation | NOT STATED | Whole system | NOT STATED | NOT STATED | Logged in Sec 6. |
| NFR-MT-04 | N5.4 Tenant settings | NOT STATED | Whole system | NOT STATED | NOT STATED | Logged in Sec 6. |
| NFR-MT-05 | N5.5 Tenant administrator | Account Admin (account administrators linked to account/organisation) | Whole system | STATED | p.2 (Sec 3), p.3 (Sec 4), p.6 (Sec 7) | NOT APPLICABLE |
| NFR-MT-06 | N5.6 Tenant limits | Maximum number of users per licence and maximum number of devices per user (positive integers) | Whole system | STATED | p.3 (Sec 4), p.4 (Rule 9) | Storage/usage quotas not stated. |

## 5. Links

| Feature | Business requirement it meets | Business rules that control it | Entities it uses |
|---|---|---|---|
| FEA-01 | BRQ-01, BRQ-05 | BR-18 | ENT-32 |
| FEA-02 | BRQ-01, BRQ-03 | BR-01, BR-05, BR-19 | ENT-01, ENT-02, ENT-04 |
| FEA-03 | BRQ-01, BRQ-02, BRQ-05 | BR-04, BR-11, BR-18 | ENT-05 |
| FEA-04 | BRQ-03, BRQ-05 | NONE | ENT-06 |
| FEA-05 | BRQ-03, BRQ-05 | NONE | ENT-07 |
| FEA-06 | BRQ-03, BRQ-05 | BR-17 | ENT-08, ENT-30, ENT-37 |
| FEA-07 | BRQ-01, BRQ-05 | BR-19 | ENT-09 |
| FEA-08 | BRQ-01 | BR-02, BR-11 | ENT-10, ENT-11 |
| FEA-09 | BRQ-01, BRQ-02, BRQ-04 | BR-02, BR-03, BR-11, BR-12 | ENT-12 |
| FEA-10 | BRQ-01 | BR-02 | ENT-13 |
| FEA-11 | BRQ-01, BRQ-02, BRQ-03 | BR-02, BR-04 | ENT-12, ENT-14, ENT-37 |
| FEA-12 | BRQ-01 | BR-02, BR-04 | ENT-15 |
| FEA-13 | BRQ-04 | BR-08, BR-09, BR-11 | ENT-16 |
| FEA-14 | BRQ-04 | BR-07, BR-09, BR-11 | ENT-17, ENT-18 |
| FEA-15 | BRQ-04 | BR-10 | ENT-19, ENT-20 |
| FEA-16 | BRQ-04 | BR-08 | ENT-20 |
| FEA-17 | BRQ-01 | BR-02, BR-04 | ENT-22 |
| FEA-18 | BRQ-01, BRQ-04 | BR-03 | ENT-21 |
| FEA-19 | BRQ-03 | BR-04 | ENT-23 |
| FEA-20 | BRQ-06 | BR-01, BR-05, BR-06 | ENT-01, ENT-03, ENT-04, ENT-31 |
| FEA-21 | BRQ-06 | BR-13, BR-14 | ENT-24, ENT-25 |
| FEA-22 | BRQ-06 | BR-11, BR-16 | ENT-26 |
| FEA-23 | BRQ-06 | BR-15, BR-19 | ENT-27, ENT-28 |
| FEA-24 | BRQ-06 | BR-15, BR-17 | ENT-27, ENT-29 |
| FEA-25 | BRQ-03 | BR-18 | ENT-33, ENT-34 |
| FEA-26 | BRQ-03 | NONE | ENT-35 |
| FEA-27 | BRQ-03 | NONE | ENT-36 |
| FEA-28 | BRQ-01, BRQ-02 | NONE | ENT-38 |

| Obligation | Entities covered |
|---|---|
| NFR-CMP-02 | ENT-02, ENT-04, ENT-05, ENT-09, ENT-19, ENT-28 |

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
|---|---|---|---|---|---|
| GAP-01 | NOT STATED | Section 1 Source document | What are the official version number and publication date of the docket PDF? | NOT STATED | NOT STATED |
| GAP-02 | NOT STATED | Section 1 OSG version used | What is the official version number of the OSG template? | NOT STATED | NOT STATED |
| GAP-03 | CONFLICTING | MOD-01 | Should Master data be included in Phase 1 foundation tasks (B1–B23) as stated in the module table on p.6? | NOT STATED | NOT STATED |
| GAP-04 | CONFLICTING | Section 7 module count (p.6) | Does the project have 6 individual modules or 8 individual modules (since 3 common + 8 individual = 11 total)? | NOT STATED | NOT STATED |
| GAP-05 | CONFLICTING | MOD-04 | Are credentials, sessions (identity only), audit trail, consent records, and blocking lists owned by Member A (Administration) or Team (shared team items, Phase 4)? | NOT STATED | NOT STATED |
| GAP-06 | CONFLICTING | MOD-06 | Is Gig marketplace scheduled in Phase 2 (p.8) or Phase 3 (p.6)? | NOT STATED | NOT STATED |
| GAP-07 | CONFLICTING | MOD-10, MOD-11 | Are Notifications/preferences/community and Analytics layer scheduled in Phase 3 owned by an Assigned member (p.6) or Phase 4 owned by Team (p.10)? | NOT STATED | NOT STATED |
| GAP-08 | CONFLICTING | FEA-19, FR-19 | Is blocking mandatory (as required by p.2 Rules You Must Honour) or Tier 2 expected (optional with justification, p.3)? | NOT STATED | NOT STATED |
| GAP-09 | CONFLICTING | FEA-27, FR-29 | Are support tickets and FAQs mandatory core workflows (p.2) or Tier 2 expected domains (p.3)? | NOT STATED | NOT STATED |
| GAP-10 | NOT STATED | ACT-09, ROL-09 | What are the exact goals and CRUD permissions of the Placement Officer (TPO) role? | NOT STATED | NOT STATED |
| GAP-11 | NOT STATED | ENT-05 | What lifecycle stages (if any) apply to Candidate Profile? | NOT STATED | NOT STATED |
| GAP-12 | NOT STATED | BRQ-01 | What numeric success measure confirms legacy systems are consolidated? | NOT STATED | NOT STATED |
| GAP-13 | NOT STATED | BRQ-03 | What numeric candidate retention target must the platform achieve? | NOT STATED | NOT STATED |
| GAP-14 | NOT STATED | NFR-SCA-01 | What are the total registered user counts for non-candidate roles (employers, recruiters, consultants, TPOs, admins)? | NOT STATED | NOT STATED |
| GAP-15 | NOT STATED | NFR-SCA-02 | How many peak concurrent active users must the system support? | NOT STATED | NOT STATED |
| GAP-16 | NOT STATED | NFR-SCA-04 | What annual percentage data/user growth must the system plan for? | NOT STATED | NOT STATED |
| GAP-17 | NOT STATED | NFR-SCA-05 | What is the maximum acceptable response time (in seconds) at peak load, and what is the missing Section 10 measurement method? | NOT STATED | NOT STATED |
| GAP-18 | NOT STATED | NFR-SCA-06 | What percentage monthly availability (uptime) is required? | NOT STATED | NOT STATED |
| GAP-19 | NOT STATED | NFR-CMP-01 | Which specific laws, regulations, or compliance standards apply to this platform? | NOT STATED | NOT STATED |
| GAP-20 | NOT STATED | NFR-CMP-03 | What are the consent purposes and how may a user withdraw consent? | NOT STATED | NOT STATED |
| GAP-21 | NOT STATED | NFR-CMP-04 | What are the exact data retention durations (months/years) per entity for deletion on request and on inactivity? | NOT STATED | NOT STATED |
| GAP-22 | NOT STATED | NFR-CMP-05 | In which country or region must data reside? | NOT STATED | NOT STATED |
| GAP-23 | NOT STATED | NFR-SEC-03 | Must encryption apply in transit, at rest, or both? | NOT STATED | NOT STATED |
| GAP-24 | NOT STATED | NFR-SEC-06 | What are the RPO (hours of data loss allowed) and RTO (hours of downtime allowed) referenced in missing Section 10? | NOT STATED | NOT STATED |
| GAP-25 | NOT STATED | NFR-UX-01, NFR-UX-02, NFR-UX-04, NFR-UX-06 | Which client devices, WCAG accessibility level, ease-of-use targets, and user-facing error messages apply? | NOT STATED | NOT STATED |
| GAP-26 | NOT STATED | NFR-UX-03 | Which specific UI languages must be supported and which is the default fallback language? | NOT STATED | NOT STATED |
| GAP-27 | NOT STATED | NFR-MT-03, NFR-MT-04 | Should tenant data separation use shared tables, separate schemas, or separate databases, and what settings can each tenant change? | NOT STATED | NOT STATED |
| GAP-28 | Missing link / section | Source references (p.2, p.4, p.6, p.10, p.11) | Where are missing Sections 8 (KPIs), 10 (benchmarking method and RTO), 12 (loading 10M profiles), and the Section 7 module design checklist referenced in the PDF? | NOT STATED | NOT STATED |
| GAP-29 | Missing link | Section 5 (FEA-04, FEA-05, FEA-26, FEA-27, FEA-28) | Which business rules control resume versions/templates, self-assessments/course enrolments, community posts/referrals, support tickets/FAQs, and analytics reporting marts? | NOT STATED | NOT STATED |

## 7. Text left out

| Source | What it covers | Why it was left out |
|---|---|---|
| p.1 (Cover) | Hackathon duration (2 days), team size (3 to 5), engine choice (PostgreSQL or MySQL), confidentiality notice | Project dates, team logistics, and technology preference |
| p.2 (Sec 1 Scope) | Out-of-scope UI building, live external service integration, ETL/data migration, laptop seed logistics | Project scope logistics belonging to later steps |
| p.2 (Sec 3) | Sub-roles inside an employer organisation (separate posting, interviewing, pipeline roles) | Explicitly marked out of scope for this version |
| p.3 (Sec 4 Tier 3) | Optional stretch reference domains (salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, feature flags) | Optional stretch coverage not assigned to a module |
| p.3 (Sec 4) | Competitive coverage benchmark instructions (Naukri, Monster, LinkedIn comparison task) | Hackathon deliverable instruction, not a system requirement (goal captured in BRQ-05) |
| p.4 (Sec 5 Rule 1 & 8) | Physical naming conventions (snake_case, singular nouns, idx_, uq_, reserved keyword check, partitions/views) | Database design implementation preferences |
| p.4 (Sec 5 Rule 2 & 3) | Technical column typing details (surrogate key type, E.164 format, UTF-8, UTC timestamps, coordinate precision) | Technical design preferences (referenced only where constraining rules/FRs) |
| p.5 (Sec 6) | Minimum recommended laptop hardware (16–32 GB RAM, 8 CPU cores, 512 GB SSD, Docker/PostgreSQL/MySQL, scripting language) and extrapolation method | Environment and technology preferences |
| p.6–11 (Sec 7) | Hackathon delivery milestones, owners (Member A/B/C/Team), and backlog deliverables (B1–B82) | Project plan and delivery schedule (module list and conflicts extracted) |
| p.12 | Closing motivational message ("Good luck") | Marketing/encouragement text, not a requirement |

## 8. Words and short forms

| Term | Meaning in this project |
|---|---|
| E.164 | International phone number format including country code, paired with a separate country field |
| ETL | Extract, transform, and load (data migration process explicitly out of scope for this docket) |
| FAQ | Frequently asked questions |
| KPI | Key performance indicator (referenced in missing Section 8) |
| OSG | Output schema graph |
| p50, p95, p99 | Latency percentiles used to measure baseline query performance |
| PII | Personally identifiable information requiring encryption, tokenisation, or masking |
| RPO | Recovery point objective (hours of data loss allowed) |
| RTO | Recovery time objective (hours the system may be down; referenced in missing Section 10) |
| TPO | Placement Officer (campus/placement actor role) |
| UTF-8 | Character encoding standard used end to end for all stored text |

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
|---|---|---|---|---|---|
| 1.0 | 2026-12-30 | First version | 194 items added (182 STATED, 3 INFERRED, 9 CONFLICTING) and 29 open gaps | Initial requirement extraction from Talentra-Database-Design-Hackathon-Docket.pdf | Gemini Helium (Medium), trial_2 |