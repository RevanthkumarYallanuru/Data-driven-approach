# Requirement analysis: Talentra: Job Search and Demand Management Platform

## 1. Document details

| Detail | Value |
| --- | --- |
| Project | Talentra: Job Search and Demand Management Platform |
| Source document | Talentra-Database-Design-Hackathon-Docket.pdf, version NOT STATED, date NOT STATED |
| OSG version used | Dec 29, 2026 (@TGL) |
| Prepared by | Gemini Helium (Medium), trial_1 |
| Reviewed by | NOT REVIEWED |
| Document version | 1.0 |

## 2. Requirement in numbers

Talentra is a job search and demand management platform designed to replace inconsistent legacy systems with a unified operational and analytical database spanning hiring, staffing, gig work, sourcing, licensing, subscriptions, wallet credits, notifications, and analytics. It serves candidates (including gig workers), employers/client organisations, recruiters, consultants, placement officers (TPOs), and platform administrators. The biggest gaps are missing quantitative non-functional targets (total/peak users, growth, availability, latency, RPO/RTO), missing legal/compliance details (laws, residency, retention durations), missing role-to-feature permission details, and missing Sections 8, 10, and 12 referenced by the docket.

| ID | Count | Number |
| --- | --- | --- |
| Q1 | Modules | 12 |
| Q2 | Sub-modules | 0 |
| Q3 | Features | 28 |
| Q4 | Functional requirements | 30 |
| Q5 | Stakeholders | 7 |
| Q6 | Actors | 18 |
| Q7 | Roles | 9 |
| Q8 | Workflows | 11 |
| Q9 | Business requirements | 5 |
| Q10 | Business rules | 20 |
| Q11 | Data entities | 35 |
| Q12 | Non-functional requirements (Q13 to Q17 added) | 14 |
| Q13 | Scalability requirements | 1 |
| Q14 | Compliance requirements | 3 |
| Q15 | Security requirements | 4 |
| Q16 | User experience requirements | 2 |
| Q17 | Multi-tenancy requirements | 4 |
| Q18 | Laws and standards | 0 |
| Q19 | Total items (Q1 to Q12 added) | 189 |
| Q20 | Items STATED | 186 |
| Q21 | Items INFERRED | 3 |
| Q22 | Items CONFLICTING | 0 |
| Q23 | Open gaps | 32 |

## 3. Functional requirements

### 3.1 Modules and features (F1)

#### Modules and sub-modules (F1.1, F1.2)

| ID | Name | Belongs to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| MOD-01 | Master data | Whole system | STATED | p. 6, Sec 7 | Covers cities, states, countries, skills, qualifications, industries, job roles, employment/work types, languages, enumerations, UI translation keys. |
| MOD-02 | Profile | Whole system | STATED | p. 6, Sec 7 | Common module covering candidate identity/contact, education, experience, skills, languages, resumes, projects, assessments, courses, views, activity, referrals. |
| MOD-03 | Jobs and Applications | Whole system | STATED | p. 6, Sec 7 | Common module covering job requirements, positions, questionnaires, publish state, applications, pipeline, shortlists, interviews, offers, joins, rejections. |
| MOD-04 | Administration | Whole system | STATED | p. 6, Sec 7 | Covers users, credentials, roles, permissions, identity sessions, audit trail, consent records, blocking lists. |
| MOD-05 | Organisation and account | Whole system | STATED | p. 6, Sec 7 | Covers employer/client organisations, locations, tax/registration IDs, verification, recruiter mapping, account admins, status, hierarchy. |
| MOD-06 | Gig marketplace | Whole system | STATED | p. 6, Sec 7 | Covers gig requests, gig worker profiles, availability, applications, assignments, handoff references, earnings references, lists/blacklists, ratings. |
| MOD-07 | Licences, seats, devices and sessions | Whole system | STATED | p. 6, Sec 7 | Covers subscription licences, user/device limits, seat allocation, device registration, active sessions, login history, session limits, revocation. |
| MOD-08 | Sourcing and consultant requests | Whole system | STATED | p. 6, Sec 7 | Covers sourcing requests, consultant openness, accept/decline, bulk outreach batches/recipients, candidate sourcing shortlists. |
| MOD-09 | Subscriptions, wallet, payments and download history | Whole system | STATED | p. 6, Sec 7 | Covers plans, subscription periods, renewals, cancellations, entitlements, payment orders, invoices, refunds, wallet ledger, credit consumption, profile downloads. |
| MOD-10 | Notifications, preferences and community | Whole system | STATED | p. 6, Sec 7 | Covers notification/job alert/language/privacy preferences, delivery status, community posts/reactions, support tickets, FAQs, referral events. |
| MOD-11 | Analytics layer and reporting marts | Whole system | STATED | p. 6, Sec 7 | Covers star schema, dimensions, facts, aggregates for KPIs. |
| MOD-12 | Optional stretch coverage (Tier 3 domains) | Whole system | STATED | p. 3, Sec 4; p. 6, Sec 7 | Optional domains not assigned to a core module: salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, feature flags. |
| NOT APPLICABLE | NOT APPLICABLE | NOT APPLICABLE | NOT APPLICABLE | p. 6, Sec 7 | Source defines 11 core modules and optional Tier 3 coverage without formal sub-modules. Not counted in Q2. |

#### Features (F1.3)

| ID | Feature | Module | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| FEA-01 | Manage master data and reference lookups | MOD-01 | STATED | p. 3, Sec 4; p. 6, Sec 7 | Includes geographic, skill, industry, job role, language, and UI translation lookups. |
| FEA-02 | Candidate registration and login | MOD-04 | STATED | p. 2, Sec 2; p. 3, Sec 4 | Uses identity accounts, credentials, and sessions. |
| FEA-03 | Manage candidate profile, projects, and languages | MOD-02 | STATED | p. 2, Sec 2; p. 3, Sec 4 | Covers personal/contact details, education, work experience, skills, languages, projects. |
| FEA-04 | Create and manage resume versions and templates | MOD-02 | STATED | p. 2, Sec 2; p. 3, Sec 4 | Supports resume creation and versioning. |
| FEA-05 | Complete candidate self-assessment and record scores | MOD-02 | STATED | p. 2, Sec 2; p. 3, Sec 4 | Covers assessments and scores. |
| FEA-06 | Track profile completion, views, activity, and course enrolments | MOD-02 | STATED | p. 3, Sec 4; p. 6, Sec 7 | Tier 2 expected domains. |
| FEA-07 | Register and verify employer and client organisations and hierarchy | MOD-05 | STATED | p. 2, Sec 2; p. 3, Sec 4 | Includes locations and tax/registration identifiers. |
| FEA-08 | Map recruiters to employer organisations | MOD-05 | STATED | p. 2, Sec 3; p. 3, Sec 4; p. 6, Sec 7 | Effective-dated recruiter mapping noted on p. 8 B34. |
| FEA-09 | Post and manage job requirements | MOD-03 | STATED | p. 2, Sec 2; p. 3, Sec 4 | Includes publish state, positions, consultant openness, and 8 job categories. |
| FEA-10 | Create questionnaires attached to job requirements | MOD-03 | STATED | p. 2, Sec 2; p. 6, Sec 7 | Core workflow. |
| FEA-11 | Search jobs and track candidate search and application history | MOD-03 | STATED | p. 2, Sec 2; p. 3, Sec 4 | Includes Tier 2 history. |
| FEA-12 | Apply to jobs and track application status pipeline | MOD-03 | STATED | p. 2, Sec 2; p. 3, Sec 4 | Pipeline: applied, shortlisted, interviewed, offered, joined, rejected. |
| FEA-13 | Shortlist and bookmark candidates | MOD-03 | STATED | p. 3, Sec 4; p. 6, Sec 7 | Includes shortlist and bookmark history. |
| FEA-14 | Source candidates and run bulk outreach | MOD-08 | STATED | p. 2, Sec 2; p. 6, Sec 7 | Includes outreach batches and recipients. |
| FEA-15 | Submit, accept, or decline consultant sourcing requests | MOD-08 | STATED | p. 2, Sec 2; p. 3, Sec 4 | Scoped to requirements open to consultants. |
| FEA-16 | Block users and companies | MOD-04 | STATED | p. 2, Sec 2 & 3; p. 6, Sec 7 | Covers candidates, employers, recruiters, consultants. |
| FEA-17 | Manage users, roles, permissions, consent records, and audit trail | MOD-04 | STATED | p. 2, Sec 3; p. 3, Sec 4; p. 6, Sec 7 | Includes system error logging. |
| FEA-18 | Manage gig worker profiles, availability, offerings, and charge rates | MOD-06 | STATED | p. 2, Sec 2; p. 3, Sec 4 | Separate from permanent/temporary candidate profiles. |
| FEA-19 | Post gig requests, apply, accept/reject, and hand off fulfilment | MOD-06 | STATED | p. 2, Sec 2; p. 3, Sec 4; p. 5, Sec 6 | One-directional bids; external fulfilment handoff reference. |
| FEA-20 | Manage favourite/blacklisted gig workers, ratings, and earnings references | MOD-06 | STATED | p. 2, Sec 2; p. 3, Sec 4 | Earnings sourced from external fulfilment system. |
| FEA-21 | Manage licences, seats, registered devices, active sessions, and revocation | MOD-07 | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 9; p. 6, Sec 7 | Enforces max users per licence and max devices per user. |
| FEA-22 | Manage subscription plans, renewals, cancellations, and entitlements | MOD-09 | STATED | p. 3, Sec 4; p. 6, Sec 7 | Non-overlapping periods per licence. |
| FEA-23 | Manage payments, invoices, refunds, wallet recharges, and credit consumption | MOD-09 | STATED | p. 2, Sec 2; p. 3, Sec 4; p. 4, Sec 5 Rule 10 | Append-only payment and wallet ledger. |
| FEA-24 | Track candidate profile download history | MOD-09 | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 10; p. 6, Sec 7 | Append-only record with credit deduction. |
| FEA-25 | Manage preferences, notifications, and job alerts | MOD-10 | STATED | p. 2, Sec 2; p. 3, Sec 4; p. 6, Sec 7 | Includes notification delivery status. |
| FEA-26 | Manage community posts, reactions, referrals, support tickets, and FAQs | MOD-10 | STATED | p. 2, Sec 2; p. 3, Sec 4; p. 6, Sec 7 | Includes Tier 2 expected domains. |
| FEA-27 | Provide analytics layer and reporting marts | MOD-11 | STATED | p. 2, Sec 1; p. 6, Sec 7 | Star schema, dimensions, facts, aggregates. |
| FEA-28 | Provide optional Tier 3 reference data | MOD-12 | STATED | p. 3, Sec 4; p. 6, Sec 7 | Salary benchmarks, company ratings, trending jobs, dashboard aggregates, feature flags. |

#### Functional requirements (F1.4, F1.5, F1.6)

| ID | Feature | The system shall | Priority | Acceptance criterion | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-01 | FEA-01 | Store master data for cities, states, countries, skills, qualifications, industries, job roles, employment types, work types, and languages. | Must (INFERRED) | All master data reference lookups can be queried by code and language. | STATED | p. 3, Sec 4; p. 6, Sec 7 | Priority inferred from Tier 1 mandatory classification. |
| FR-02 | FEA-01 | Hold every fixed set of enumeration values in a lookup table with code, display name per UI language, active flag, and sort order. | Must (INFERRED) | No free-text enumeration columns exist; lookup rows return active flag and translated display name. | STATED | p. 4, Sec 5 Rule 3; p. 6, Sec 7 | Priority inferred from mandatory data standards. |
| FR-03 | FEA-02 | Register candidates and authenticate logins with user credentials and session tracking. | Must (INFERRED) | A candidate account with valid credentials creates an active session record. | STATED | p. 2, Sec 2; p. 3, Sec 4 | Priority inferred from Tier 1 mandatory classification. |
| FR-04 | FEA-03 | Store candidate personal details, contact details, education, work experience, skills, languages, and projects with role, duration, and outcome. | Must (INFERRED) | All core profile sections and project fields are persisted and retrievable per candidate. | STATED | p. 3, Sec 4 | Priority inferred from Tier 1 mandatory classification. |
| FR-05 | FEA-04 | Store candidate resume versions and templates. | Should (INFERRED) | Multiple resume versions can be stored and linked to a candidate. | STATED | p. 2, Sec 2; p. 3, Sec 4 | Priority inferred from Tier 2 expected classification. |
| FR-06 | FEA-05 | Record candidate self-assessments, assessments, and scores. | Should (INFERRED) | Assessment records and scores are stored per candidate. | STATED | p. 2, Sec 2; p. 3, Sec 4 | Priority inferred from Tier 2 expected classification. |
| FR-07 | FEA-06 | Record profile completion scores, course enrolments, profile view history (actor and timestamp), and candidate activity logs (login, profile update, resume download). | Should (INFERRED) | Each view and activity event stores actor, subject, and UTC timestamp. | STATED | p. 3, Sec 4 | Priority inferred from Tier 2 expected classification. |
| FR-08 | FEA-07 | Store employer and client organisations with company details, locations, tax/registration identifiers, verification status, account admins, status, and hierarchy. | Must (INFERRED) | Verified organisations and parent-child hierarchies are persisted with verification status. | STATED | p. 2, Sec 2; p. 3, Sec 4; p. 6, Sec 7 | Priority inferred from Tier 1 mandatory classification. |
| FR-09 | FEA-08 | Map recruiters to employer organisations with effective dates. | Must (INFERRED) | Each recruiter maps to an owning organisation and only accesses that organisation's jobs. | STATED | p. 2, Sec 3; p. 3, Sec 4; p. 8, Sec 7 B34 | Priority inferred from mandatory privilege rule. |
| FR-10 | FEA-09 | Create and manage job requirements with positions, requirements, publish state, status, consultant openness, and job category. | Must (INFERRED) | All 8 job categories can be created with publish state and consultant openness flag. | STATED | p. 2, Sec 2; p. 3, Sec 4 | Priority inferred from Tier 1 mandatory classification. |
| FR-11 | FEA-10 | Attach questionnaires to job requirements. | Must (INFERRED) | A questionnaire links to a valid job requirement via foreign key. | STATED | p. 2, Sec 2; p. 6, Sec 7 | Priority inferred from Core Workflows and Phase 1 scope. |
| FR-12 | FEA-11 | Support job search and record candidate job search and application history. | Should (INFERRED) | Search and application history entries are retrievable per candidate. | STATED | p. 2, Sec 2; p. 3, Sec 4 | Priority inferred from Tier 2 expected classification. |
| FR-13 | FEA-12 | Record job applications and track status through applied, shortlisted, interviewed, offered, joined, and rejected stages. | Must (INFERRED) | Every application holds a valid lookup stage and transition history. | STATED | p. 2, Sec 2; p. 3, Sec 4 | Priority inferred from Tier 1 mandatory classification. |
| FR-14 | FEA-13 | Record candidate shortlists and employer/recruiter bookmark history. | Should (INFERRED) | Shortlist and bookmark entries link actor, candidate, and timestamp. | STATED | p. 3, Sec 4; p. 6, Sec 7 | Priority inferred from Tier 2 expected classification. |
| FR-15 | FEA-14 | Record candidate sourcing actions and bulk outreach batches and recipients. | Must (INFERRED) | Each bulk outreach batch stores linked recipient candidates. | STATED | p. 2, Sec 2; p. 6, Sec 7 | Priority inferred from Tier 1 mandatory classification. |
| FR-16 | FEA-15 | Record consultant sourcing requests and employer acceptance or decline decisions. | Must (INFERRED) | Requests are permitted only for job requirements marked open to consultants. | STATED | p. 2, Sec 2 & 3; p. 3, Sec 4 | Priority inferred from Tier 1 mandatory classification. |
| FR-17 | FEA-16 | Maintain blocking lists for candidates, employers, recruiters, and consultants and hide blocked parties from viewing the blocker. | Must (INFERRED) | A blocked party query returns zero visibility of the blocking candidate. | STATED | p. 2, Sec 2 & 3; p. 6, Sec 7 | Priority inferred from mandatory privilege rule. |
| FR-18 | FEA-17 | Store users, credentials, roles, permissions, identity sessions, consent records, append-only audit trail, and system error logs. | Must (INFERRED) | Application users cannot update or delete audit trail entries. | STATED | p. 2, Sec 3; p. 3, Sec 4; p. 4, Sec 5 Rule 4 | Priority inferred from Tier 1 mandatory classification. |
| FR-19 | FEA-18 | Store separate gig worker profiles with availability, service offerings, and charge rates. | Must (INFERRED) | Gig worker profile attributes exist separately from permanent/temporary candidate records. | STATED | p. 2, Sec 2; p. 3, Sec 4 | Priority inferred from Tier 1 mandatory classification. |
| FR-20 | FEA-19 | Store short-duration gig requests with start/end window and fixed or rate-based price, one-way gig applications, and requester accept/reject decisions. | Must (INFERRED) | Bids flow only from gig worker to requester, and end date is not earlier than start date. | STATED | p. 2, Sec 2; p. 3, Sec 4 | Priority inferred from Tier 1 mandatory classification. |
| FR-21 | FEA-19 | Store external fulfilment handoff reference and reconciled assignment status for accepted gigs. | Must (INFERRED) | Accepted gig assignment stores handoff reference without internal fulfilment execution. | STATED | p. 2, Sec 2; p. 5, Sec 6 | Priority inferred from Tier 1 mandatory classification. |
| FR-22 | FEA-20 | Store requester favourite and blacklisted gig workers, completed gig ratings, and external earnings references (estimated, total, projected). | Must (INFERRED) | Ratings link to completed gigs; earnings figures link as external integration boundary references. | STATED | p. 2, Sec 2; p. 3, Sec 4 | Priority inferred from Tier 1 mandatory classification. |
| FR-23 | FEA-21 | Store subscription licences, positive-integer max users and max devices per user, seat allocation, registered devices, active sessions, login history, and revocation events. | Must (INFERRED) | Exceeding device limit at login is rejected and recorded in the audit trail. | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 9; p. 6, Sec 7 | Priority inferred from Tier 1 mandatory classification. |
| FR-24 | FEA-22 | Store subscription plans, non-overlapping subscription periods, renewals, cancellations, and entitlements per plan. | Must (INFERRED) | Overlapping subscription periods for the same licence are rejected. | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 10; p. 6, Sec 7 | Priority inferred from Tier 1 mandatory classification. |
| FR-25 | FEA-23 | Store payment orders, payment status, invoices, refunds, wallet balances, append-only wallet ledger entries, and credit consumption for postings, profile downloads, and outreach. | Must (INFERRED) | Corrections post as new entries referencing the original, never as updates; no raw card/bank data stored. | STATED | p. 2, Sec 2; p. 3, Sec 4; p. 4, Sec 5 Rule 10; p. 5, Sec 6 | Priority inferred from Tier 1 mandatory classification. |
| FR-26 | FEA-24 | Record append-only profile download history capturing actor, downloaded candidate, timestamp, and credit deduction. | Must (INFERRED) | Each download inserts an immutable row with actor, subject, UTC timestamp, and credit deduction. | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 10; p. 6, Sec 7 | Priority inferred from Tier 1 mandatory classification. |
| FR-27 | FEA-25 | Store notification preferences, language preference, job alert preferences, privacy settings, and notification delivery status without storing message bodies longer than required for audit. | Must (INFERRED) | Preferences and delivery statuses are retrievable per user. | STATED | p. 2, Sec 2; p. 3, Sec 4; p. 5, Sec 6; p. 6, Sec 7 | Priority inferred from Tier 1 mandatory classification. |
| FR-28 | FEA-26 | Store community posts, reactions, referral tracking/events, support tickets, and FAQs. | Should (INFERRED) | Each entity persists and links to its owning user where applicable. | STATED | p. 2, Sec 2; p. 3, Sec 4; p. 6, Sec 7 | Priority inferred from Tier 2 expected classification. |
| FR-29 | FEA-27 | Provide an analytics layer with star schema, dimensions, facts, and KPI aggregates separated by naming prefix from transactional tables. | Must (INFERRED) | Analytical objects use a distinct prefix and join facts to dimensions. | STATED | p. 2, Sec 1; p. 4, Sec 5 Rule 8; p. 6, Sec 7 | Priority inferred from mandatory purpose and Rule 8. |
| FR-30 | FEA-28 | Optionally store Tier 3 reference domains: salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, and feature flags. | Could (INFERRED) | Added only as a separate clearly labelled module if implemented. | STATED | p. 3, Sec 4; p. 6, Sec 7 | Priority inferred from Tier 3 optional classification. |

### 3.2 Roles and actors (F2)

#### Stakeholders (F2.1)

| ID | Stakeholder | Status | Source | Note |
| --- | --- | --- | --- | --- |
| STK-01 | Northbridge Workforce Systems | STATED | p. 1; p. 2, Sec 1 | Platform operator seeking to replace legacy systems. |
| STK-02 | Candidates (including gig workers) | STATED | p. 2, Sec 1 & 2 | Job seekers and gig applicants. |
| STK-03 | Employers and client organisations | STATED | p. 2, Sec 1 & 2; p. 3, Sec 4 | Organisations posting requirements and hiring. |
| STK-04 | Recruiters | STATED | p. 2, Sec 1 | Company-mapped recruiters managing requirements and outreach. |
| STK-05 | Consultants | STATED | p. 2, Sec 1 & 2 | Freelance recruiters in the consultant marketplace. |
| STK-06 | Placement Officers (TPO) | STATED | p. 2, Sec 1 & 3 | Campus/placement stakeholders. |
| STK-07 | Platform administrators | STATED | p. 2, Sec 1 & 3 | Super Admin, Admin, and Account Admin stakeholders. |

#### Actors (F2.2, F2.3, F2.6)

| ID | Actor | Actor type | Roles held | Goal | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ACT-01 | Super Admin | Person | ROL-01 | NOT STATED | STATED | p. 2, Sec 3 | Listed actor; detailed goals not stated. |
| ACT-02 | Admin | Person | ROL-02 | NOT STATED | STATED | p. 2, Sec 3 | Listed actor; detailed goals not stated. |
| ACT-03 | Account Admin | Person | ROL-03 | Administer account profile and organisation hierarchy | STATED | p. 2, Sec 3; p. 3, Sec 4; p. 6, Sec 7 | Listed actor. |
| ACT-04 | Guest | Person | ROL-04 | NOT STATED | STATED | p. 2, Sec 3 | Listed actor; detailed goals not stated. |
| ACT-05 | Candidate | Person | ROL-05 | Register, build profile/resume, self-assess, search and apply for jobs or gigs | STATED | p. 2, Sec 2 & 3 | Includes gig workers with separate gig profile. |
| ACT-06 | Employer | Person | ROL-06 | Register/verify organisation, post jobs/gigs, manage requests, shortlist, hire, rate gigs | STATED | p. 2, Sec 2 & 3 | Also acts as requester for gig requests. |
| ACT-07 | Recruiter | Person | ROL-07 | Act on company-assigned job requirements, source and contact candidates | STATED | p. 2, Sec 2 & 3 | Cannot register candidates on their behalf. |
| ACT-08 | Consultant | Person | ROL-08 | Request to source and work on job requirements open to consultants | STATED | p. 2, Sec 2 & 3 | Freelance recruiter. |
| ACT-09 | Placement Officer (TPO) | Person | ROL-09 | NOT STATED | STATED | p. 2, Sec 3 | Listed actor; detailed goals not stated. |
| ACT-10 | Payment gateway | External system | NOT APPLICABLE | Process payment transactions and return status/references | STATED | p. 5, Sec 6 | Does not store card/bank data in Talentra. |
| ACT-11 | Identity verification service | External system | NOT APPLICABLE | Perform national identity checks and return outcome/token | STATED | p. 5, Sec 6 | No raw identity numbers in clear text. |
| ACT-12 | Company registration and tax verification | External system | NOT APPLICABLE | Verify company registration and tax identifiers | STATED | p. 5, Sec 6 | Stores status and lookup identifiers. |
| ACT-13 | Gig fulfilment system | External system | NOT APPLICABLE | Execute accepted gig fulfilment and provide reconciled status and earnings | STATED | p. 2, Sec 2; p. 5, Sec 6 | External integration boundary. |
| ACT-14 | Legacy job and candidate systems | External system | NOT APPLICABLE | Provide migration and periodic sync data for jobs and candidates | STATED | p. 5, Sec 6 | Sync direction/conflict rules to be defined. |
| ACT-15 | Messaging and notification providers | External system | NOT APPLICABLE | Deliver email, SMS, and messaging app notifications and return delivery status | STATED | p. 5, Sec 6 | External provider. |
| ACT-16 | Social sharing | External system | NOT APPLICABLE | Receive outbound share links | STATED | p. 5, Sec 6 | Talentra stores share events only. |
| ACT-17 | Mapping and geolocation service | External system | NOT APPLICABLE | Provide coordinates and place references | STATED | p. 5, Sec 6 | Optional boundary. |
| ACT-18 | Company review and salary data | External system | NOT APPLICABLE | Provide reference-only company review and salary benchmark data | STATED | p. 5, Sec 6 | Stored with source attribution and refresh date. |

#### Roles (F2.4)

| ID | Role | Status | Source | Note |
| --- | --- | --- | --- | --- |
| ROL-01 | Super Admin | STATED | p. 2, Sec 3 | Named actor/role; exact permission list NOT STATED. |
| ROL-02 | Admin | STATED | p. 2, Sec 3 | Named actor/role; exact permission list NOT STATED. |
| ROL-03 | Account Admin | STATED | p. 2, Sec 3; p. 3, Sec 4 | Account-level administrator; exact permission list NOT STATED. |
| ROL-04 | Guest | STATED | p. 2, Sec 3 | Unauthenticated/guest role; exact permission list NOT STATED. |
| ROL-05 | Candidate | STATED | p. 2, Sec 2 & 3 | Job seeker and gig applicant role. |
| ROL-06 | Employer | STATED | p. 2, Sec 2 & 3 | Employer/client/gig requester role. Sub-roles inside employer org are out of scope. |
| ROL-07 | Recruiter | STATED | p. 2, Sec 2 & 3 | Company-scoped recruiter role. |
| ROL-08 | Consultant | STATED | p. 2, Sec 2 & 3 | Freelance recruiter role scoped to open jobs. |
| ROL-09 | Placement Officer (TPO) | STATED | p. 2, Sec 3 | Named actor/role; exact permission list NOT STATED. |

#### Permissions (F2.5)

| Role | Feature | Permission | Source |
| --- | --- | --- | --- |
| ROL-01 | FEA-01 | View, Create, Edit, Approve, Delete (INFERRED) | p. 2, Sec 3; p. 6, Sec 7 |
| ROL-01 | FEA-17 | View, Create, Edit, Approve, Delete (INFERRED) | p. 2, Sec 3; p. 6, Sec 7 |
| ROL-01 | FEA-21 | View, Create, Edit, Approve, Delete (INFERRED) | p. 2, Sec 3; p. 6, Sec 7 |
| ROL-01 | FEA-27 | View (INFERRED) | p. 2, Sec 3; p. 6, Sec 7 |
| ROL-02 | FEA-07 | View, Approve | p. 2, Sec 2 & 3 |
| ROL-02 | FEA-17 | View, Edit (INFERRED) | p. 2, Sec 3 |
| ROL-02 | FEA-26 | View, Edit (INFERRED) | p. 2, Sec 2 & 3 |
| ROL-02 | FEA-27 | View (INFERRED) | p. 2, Sec 1 & 3 |
| ROL-02 | FEA-28 | View, Edit (INFERRED) | p. 3, Sec 4; p. 6, Sec 7 |
| ROL-03 | FEA-07 | View, Edit (INFERRED) | p. 2, Sec 3; p. 3, Sec 4 |
| ROL-03 | FEA-08 | View, Create, Edit, Delete (INFERRED) | p. 2, Sec 3; p. 6, Sec 7 |
| ROL-03 | FEA-21 | View, Edit (INFERRED) | p. 3, Sec 4; p. 4, Sec 5 Rule 9 |
| ROL-03 | FEA-22 | View, Create, Edit (INFERRED) | p. 3, Sec 4 |
| ROL-03 | FEA-23 | View, Create (INFERRED) | p. 2, Sec 2; p. 3, Sec 4 |
| ROL-04 | FEA-02 | Create | p. 2, Sec 2 & 3 |
| ROL-04 | FEA-11 | View (INFERRED) | p. 2, Sec 2 & 3 |
| ROL-04 | FEA-26 | View (INFERRED) | p. 2, Sec 2 & 3 |
| ROL-05 | FEA-02 | View, Create, Edit | p. 2, Sec 2 |
| ROL-05 | FEA-03 | View, Create, Edit | p. 2, Sec 2; p. 3, Sec 4 |
| ROL-05 | FEA-04 | View, Create, Edit, Delete (INFERRED) | p. 2, Sec 2; p. 3, Sec 4 |
| ROL-05 | FEA-05 | View, Create | p. 2, Sec 2; p. 3, Sec 4 |
| ROL-05 | FEA-06 | View | p. 3, Sec 4 |
| ROL-05 | FEA-11 | View | p. 2, Sec 2; p. 3, Sec 4 |
| ROL-05 | FEA-12 | View, Create | p. 2, Sec 2; p. 3, Sec 4 |
| ROL-05 | FEA-16 | View, Create, Delete (INFERRED) | p. 2, Sec 2 & 3 |
| ROL-05 | FEA-18 | View, Create, Edit | p. 2, Sec 2 |
| ROL-05 | FEA-19 | View, Create | p. 2, Sec 2 |
| ROL-05 | FEA-25 | View, Edit | p. 2, Sec 2; p. 3, Sec 4 |
| ROL-05 | FEA-26 | View, Create | p. 2, Sec 2; p. 3, Sec 4 |
| ROL-06 | FEA-07 | View, Create, Edit | p. 2, Sec 2 |
| ROL-06 | FEA-09 | View, Create, Edit | p. 2, Sec 2 |
| ROL-06 | FEA-10 | View, Create, Edit | p. 2, Sec 2 |
| ROL-06 | FEA-12 | View, Edit, Approve | p. 2, Sec 2; p. 3, Sec 4 |
| ROL-06 | FEA-13 | View, Create, Edit | p. 3, Sec 4 |
| ROL-06 | FEA-14 | View, Create | p. 2, Sec 2 |
| ROL-06 | FEA-15 | View, Approve | p. 2, Sec 2 |
| ROL-06 | FEA-16 | View, Create (INFERRED) | p. 2, Sec 2 & 3 |
| ROL-06 | FEA-19 | View, Create, Approve | p. 2, Sec 2 |
| ROL-06 | FEA-20 | View, Create, Edit | p. 2, Sec 2 |
| ROL-06 | FEA-23 | View, Create | p. 2, Sec 2; p. 3, Sec 4 |
| ROL-06 | FEA-24 | View, Create | p. 3, Sec 4 |
| ROL-06 | FEA-25 | View, Edit | p. 2, Sec 2; p. 3, Sec 4 |
| ROL-07 | FEA-09 | View, Edit | p. 2, Sec 3 |
| ROL-07 | FEA-12 | View, Edit (INFERRED) | p. 2, Sec 3; p. 3, Sec 4 |
| ROL-07 | FEA-13 | View, Create, Edit | p. 3, Sec 4 |
| ROL-07 | FEA-14 | View, Create | p. 2, Sec 2 |
| ROL-07 | FEA-24 | View, Create | p. 3, Sec 4 |
| ROL-08 | FEA-09 | View | p. 2, Sec 3 |
| ROL-08 | FEA-14 | View, Create (INFERRED) | p. 2, Sec 2 & 3 |
| ROL-08 | FEA-15 | View, Create | p. 2, Sec 2 & 3 |
| ROL-09 | FEA-09 | View (INFERRED) | p. 2, Sec 1 & 3 |
| ROL-09 | FEA-12 | View (INFERRED) | p. 2, Sec 1 & 3 |

*(Note: Full CRUD permission matrix for all roles—especially Super Admin, Admin, Account Admin, Guest, and Placement Officer—is NOT STATED; tracked in GAP-06.)*

### 3.3 Workflows (F3)

#### Workflows (F3.1, F3.2, F3.6)

| ID | Workflow | Trigger | End state | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01 | Candidate onboarding and self-assessment | Candidate starts registration | Candidate account, profile, resume, and self-assessment saved | STATED | p. 2, Sec 2 | Core workflow. |
| WF-02 | Job search, application, and status tracking | Candidate searches jobs | Application tracked through pipeline to joined or rejected | STATED | p. 2, Sec 2 | Core workflow. |
| WF-03 | Employer registration, verification, and job posting | Employer initiates registration | Organisation verified and job requirement posted | STATED | p. 2, Sec 2 | Core workflow. |
| WF-04 | Questionnaire creation for job requirements | Employer creates questionnaire | Questionnaire attached to job requirement | STATED | p. 2, Sec 2 | Core workflow. |
| WF-05 | Candidate sourcing and bulk outreach | Employer or recruiter initiates sourcing | Outreach batches and recipients recorded | STATED | p. 2, Sec 2; p. 6, Sec 7 | Core workflow. |
| WF-06 | Consultant sourcing request and decision | Consultant submits sourcing request | Employer accepts or declines request | STATED | p. 2, Sec 2 | Core workflow. |
| WF-07 | Blocking of users and companies | User initiates block | Blocked party prevented from seeing blocking candidate | STATED | p. 2, Sec 2 & 3 | Core workflow. |
| WF-08 | Wallet recharge and credit consumption | Organisation initiates recharge or credit-consuming action | Append-only wallet ledger updated and action fulfilled | STATED | p. 2, Sec 2; p. 4, Sec 5 Rule 10 | Core workflow. |
| WF-09 | Notifications and job alerts | Triggering platform or alert event | Notification delivery status recorded | STATED | p. 2, Sec 2; p. 5, Sec 6 | Core workflow. |
| WF-10 | Support tickets and FAQs | User opens support ticket or views FAQ | Ticket recorded or FAQ served | STATED | p. 2, Sec 2; p. 3, Sec 4 | Core workflow. |
| WF-11 | Gig request, application, fulfilment handoff, and rating | Requester posts gig request | Completed gig rated and reconciled earnings referenced | STATED | p. 2, Sec 2; p. 5, Sec 6 | Gig marketplace workflow. |

#### Steps (F3.3, F3.4, F3.5)

| Step | Action | Actor | Feature | Decision | Exception | Source |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01.1 | Register account and log in | ACT-05 | FEA-02 | Active session limit check: allow if below licence limit; reject otherwise | Attempt exceeding device limit logged in audit trail | p. 2, Sec 2; p. 4, Sec 5 Rule 9 |
| WF-01.2 | Build candidate profile and projects | ACT-05 | FEA-03 | NOT APPLICABLE | NOT STATED | p. 2, Sec 2; p. 3, Sec 4 |
| WF-01.3 | Create resume version | ACT-05 | FEA-04 | NOT APPLICABLE | NOT STATED | p. 2, Sec 2; p. 3, Sec 4 |
| WF-01.4 | Complete self-assessment | ACT-05 | FEA-05 | NOT APPLICABLE | NOT STATED | p. 2, Sec 2; p. 3, Sec 4 |
| WF-02.1 | Search job requirements | ACT-05 | FEA-11 | NOT APPLICABLE | NOT STATED | p. 2, Sec 2 |
| WF-02.2 | Submit job application | ACT-05 | FEA-12 | NOT APPLICABLE | NOT STATED | p. 2, Sec 2 |
| WF-02.3 | Advance application through pipeline stages | ACT-06 | FEA-12 | Stage outcome: shortlisted/interviewed/offered/joined vs rejected | NOT STATED | p. 2, Sec 2; p. 3, Sec 4 |
| WF-03.1 | Register employer/client organisation | ACT-06 | FEA-07 | NOT APPLICABLE | NOT STATED | p. 2, Sec 2 |
| WF-03.2 | Verify company registration and tax IDs | ACT-12 | FEA-07 | Verification status: verified vs unverified | External downtime behaviour NOT STATED | p. 2, Sec 2; p. 5, Sec 6 |
| WF-03.3 | Post job requirement | ACT-06 | FEA-09 | Open to consultants flag: true vs false | NOT STATED | p. 2, Sec 2; p. 3, Sec 4 |
| WF-04.1 | Create and attach questionnaire to job requirement | ACT-06 | FEA-10 | NOT APPLICABLE | NOT STATED | p. 2, Sec 2 |
| WF-05.1 | Search/shortlist candidates for outreach | ACT-07 | FEA-13 | Blocked check: exclude if candidate blocked actor | Blocked party cannot see candidate | p. 2, Sec 2 & 3 |
| WF-05.2 | Execute bulk outreach and record batch/recipients | ACT-07 | FEA-14 | Wallet credits available: proceed and deduct vs NOT STATED | NOT STATED | p. 2, Sec 2; p. 6, Sec 7 |
| WF-06.1 | Submit consultant sourcing request on open requirement | ACT-08 | FEA-15 | Requirement open to consultants: allow vs deny | Denied if requirement not open to consultants | p. 2, Sec 2 & 3 |
| WF-06.2 | Accept or decline consultant request | ACT-06 | FEA-15 | Accept vs Decline | NOT STATED | p. 2, Sec 2 |
| WF-07.1 | Add block entry for employer, recruiter, consultant, or company | ACT-05 | FEA-16 | NOT APPLICABLE | NOT STATED | p. 2, Sec 2 & 3 |
| WF-08.1 | Recharge wallet via payment gateway | ACT-06 | FEA-23 | Payment status returned by ACT-10 | External downtime behaviour NOT STATED | p. 2, Sec 2; p. 5, Sec 6 |
| WF-08.2 | Consume credits for posting, profile download, or outreach | ACT-07 | FEA-23 | Record append-only ledger entry and download history if applicable | NOT STATED | p. 2, Sec 2; p. 4, Sec 5 Rule 10 |
| WF-09.1 | Dispatch notification or job alert via provider | ACT-15 | FEA-25 | Respect user notification preferences; record delivery status | External downtime behaviour NOT STATED | p. 2, Sec 2; p. 5, Sec 6 |
| WF-10.1 | Submit support ticket or browse FAQs | ACT-05 | FEA-26 | NOT APPLICABLE | NOT STATED | p. 2, Sec 2; p. 3, Sec 4 |
| WF-11.1 | Post gig request with start/end window and price | ACT-06 | FEA-19 | Fixed vs rate-based pricing | Reject if end earlier than start | p. 2, Sec 2; p. 4, Sec 5 Rule 2 |
| WF-11.2 | Apply to gig request (one-directional) | ACT-05 | FEA-19 | Check non-overlapping gig windows for same worker | Reject overlapping gig windows | p. 2, Sec 2; p. 8, Sec 7 B35 |
| WF-11.3 | Accept or reject gig application | ACT-06 | FEA-19 | Accept (send handoff to ACT-13) vs Reject | NOT STATED | p. 2, Sec 2; p. 5, Sec 6 |
| WF-11.4 | Reconcile fulfilment status and earnings references | ACT-13 | FEA-20 | NOT APPLICABLE | External downtime behaviour NOT STATED | p. 2, Sec 2; p. 5, Sec 6 |
| WF-11.5 | Rate completed gig | ACT-06 | FEA-20 | Completed gig only | NOT STATED | p. 2, Sec 2 |

### 3.4 Business requirements and rules (F4)

#### Business requirements (F4.1, F4.2)

| ID | Business requirement | Success measure | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| BRQ-01 | Consolidate legacy job requirements, candidate profiles, and applications stored in inconsistent formats into one database | NOT STATED | STATED | p. 2, Sec 1 | Missing quantitative acceptance measure (GAP-03). |
| BRQ-02 | Improve candidate retention on platform channels | NOT STATED | STATED | p. 2, Sec 1 | Current retention stated as "low" with no numeric target (GAP-04). |
| BRQ-03 | Provide a single view of the hiring pipeline | NOT STATED | STATED | p. 2, Sec 1 | Missing quantitative measure (GAP-05). |
| BRQ-04 | Support transactional workflows and analytics at full scale | 10 million candidate profiles, 1 million job requirements, and 100 million applications | STATED | p. 2, Sec 1; p. 5, Sec 6 | Measured at laptop scale (1M profiles, 100K jobs, 5M apps) and extrapolated. |
| BRQ-05 | Exceed competitor data coverage on candidate and employer profiles | At least 3 competitor job platforms (Naukri, Monster, LinkedIn) | STATED | p. 3, Sec 4 | Goal is to exceed coverage in domains that matter to Talentra. |

#### Business rules (F4.3 to F4.6)

| ID | Business rule | Condition | Outcome | Rule exception | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BR-01 | One-directional gig bids | Gig worker applies to gig request | Requester accepts or rejects; bids do not flow in both directions | NOT APPLICABLE | STATED | p. 2, Sec 2 | Gig rule. |
| BR-02 | Separate gig worker profile | Candidate participates in gig work | Gig worker has a separate profile from permanent/temporary candidates with availability, service offerings, and charge rates | NOT APPLICABLE | STATED | p. 2, Sec 2 | Gig rule. |
| BR-03 | External gig fulfilment boundary | Gig application is accepted | Platform stores handoff reference and reconciles status; does not run fulfilment | NOT APPLICABLE | STATED | p. 2, Sec 2; p. 5, Sec 6 | Integration boundary. |
| BR-04 | External gig earnings boundary | Earnings figures recorded (estimated, total, projected) | Sourced from external fulfilment system and modelled as an integration boundary | NOT APPLICABLE | STATED | p. 2, Sec 2 | Integration boundary. |
| BR-05 | Gig rating | Gig is completed | Requester rates the completed gig | NOT APPLICABLE | STATED | p. 2, Sec 2 | Gig rule. |
| BR-06 | Non-overlapping gig windows | Assigning gig requests to a gig worker | Gig windows cannot overlap for the same gig worker | NOT APPLICABLE | STATED | p. 8, Sec 7 B35 | Enforced in keys/constraints. |
| BR-07 | Database/access-layer privilege enforcement | Any access privilege check | Enforced in the database or access layer, not only in the interface | NOT APPLICABLE | STATED | p. 2, Sec 3 | Security rule. |
| BR-08 | Recruiter company scoping | Recruiter views or acts on job requirements | May only see and act on job requirements assigned to their own company | NOT APPLICABLE | STATED | p. 2, Sec 3 | Privilege rule. |
| BR-09 | Consultant openness scoping | Consultant works on job requirements | May only work on job requirements open to consultants | NOT APPLICABLE | STATED | p. 2, Sec 3 | Privilege rule. |
| BR-10 | Blocked party visibility restriction | Candidate blocks employer, recruiter, or consultant | Blocked party must not see that candidate | NOT APPLICABLE | STATED | p. 2, Sec 3 | Privilege rule. |
| BR-11 | No recruiter candidate registration | Recruiter interacts with candidates | Recruiters cannot register candidates on a candidate's behalf; may only contact them | NOT APPLICABLE | STATED | p. 2, Sec 3 | Privilege rule. |
| BR-12 | Audit sensitive actions | Any sensitive action occurs | Recorded in the audit trail | NOT APPLICABLE | STATED | p. 2, Sec 3 | Audit rule. |
| BR-13 | Append-only audit records | Any write to audit tables | Application users cannot update or delete audit records | NOT APPLICABLE | STATED | p. 4, Sec 5 Rule 4 | Lifecycle rule. |
| BR-14 | Append-only financial ledgers | Correction to payment or wallet ledger | Recorded as a new entry referencing the original, never as an update | NOT APPLICABLE | STATED | p. 4, Sec 5 Rule 10 | Financial integrity rule. |
| BR-15 | Non-overlapping subscription periods | Creating or updating subscription periods for a licence | Periods must not overlap for the same licence | Where engine supports exclusion rule | STATED | p. 4, Sec 5 Rule 10 | Constraint rule. |
| BR-16 | Positive licence limits | Storing licence max users and max devices per user | Both values stored as explicit columns with check constraints that they are positive integers | NOT APPLICABLE | STATED | p. 4, Sec 5 Rule 9 | Licensing rule. |
| BR-17 | Device/session limit enforcement | User logs in or opens a session | Active sessions cannot exceed device limit; attempt to exceed is recorded in audit trail | Expired or revoked sessions are excluded from count | STATED | p. 4, Sec 5 Rule 9 | Licensing rule. |
| BR-18 | Append-only download and view history | Candidate profile downloaded or viewed | Record is append-only with actor, subject, timestamp, and credit deduction where applicable | NOT APPLICABLE | STATED | p. 4, Sec 5 Rule 10 | History rule. |
| BR-19 | Date range ordering | Any record with start and end date | End date cannot be earlier than start date | NOT APPLICABLE | STATED | p. 4, Sec 5 Rule 2 & 3 | Constraint rule. |
| BR-20 | Salary range ordering | Job requirement with minimum and maximum salary | Minimum salary cannot exceed maximum salary | NOT APPLICABLE | STATED | p. 4, Sec 5 Rule 2 | Constraint rule. |

### 3.5 Data entities (F5)

#### Entities (F5.1, F5.2, F5.4, F5.5, F5.6)

| ID | Entity | Key attributes | Stages | Data source | Sensitivity | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ENT-01 | User / identity account | id, email, phone, status, created_at | NOT APPLICABLE | User entry | Personal | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 6 | Email up to 254 chars lowercase; phone E.164. |
| ENT-02 | Credential | id, user_id, credential_hash, unique constraint | NOT APPLICABLE | User entry | Sensitive | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 6; p. 10, Sec 7 B56 | Sensitive class explicitly required. |
| ENT-03 | Role and permission | id, role_name, permission_code | NOT APPLICABLE | User entry | Internal | STATED | p. 3, Sec 4; p. 6, Sec 7 | Enforced in DB/access layer. |
| ENT-04 | Consent record | id, user_id, consent_status, recorded_at | NOT APPLICABLE | User entry | Personal | STATED | p. 3, Sec 4; p. 6, Sec 7 | Exact consent purpose/withdrawal NOT STATED. |
| ENT-05 | Audit trail entry | id, actor_id, action, subject, timestamp | NOT APPLICABLE | Calculated | Internal | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 4 | Append-only. |
| ENT-06 | System error log | id, error_code, message, timestamp | NOT APPLICABLE | Calculated | Internal | STATED | p. 3, Sec 4 | Tier 1 mandatory domain. |
| ENT-07 | Blocking entry | id, blocker_id, blocked_party_id, party_type | NOT APPLICABLE | User entry | Internal | STATED | p. 2, Sec 3; p. 3, Sec 4; p. 6, Sec 7 | Covers candidates, employers, recruiters, consultants. |
| ENT-08 | Master data lookup and enumeration | id, code, display_name, active_flag, sort_order | NOT APPLICABLE | Import | Public | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 3 | Cities, states, countries, skills, qualifications, industries, roles, types, languages. |
| ENT-09 | UI translation entry | id, label_key, language_code, translation_text | NOT APPLICABLE | Import | Public | STATED | p. 4, Sec 5 Rule 7; p. 6, Sec 7 | UTF-8, fallback to default language. |
| ENT-10 | Candidate profile | id, user_id, person_name, contact, education, experience, skills, languages | NOT APPLICABLE | User entry | Personal | STATED | p. 3, Sec 4 | Sensitive sub-fields (e.g. national ID token) tagged Sensitive. |
| ENT-11 | Resume version and template | id, candidate_id, template_id, resume_body, language_code | NOT APPLICABLE | User entry | Personal | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 7 | Stored in entered language. |
| ENT-12 | Profile project | id, profile_id, role, duration, outcome | NOT APPLICABLE | User entry | Personal | STATED | p. 3, Sec 4 | Candidate and gig projects. |
| ENT-13 | Assessment, score, and course enrolment | id, candidate_id, assessment_id, score, course_id | NOT APPLICABLE | User entry | Personal | STATED | p. 3, Sec 4 | Tier 2 expected domain. |
| ENT-14 | Profile view and candidate activity log | id, actor_id, candidate_id, event_type, timestamp | NOT APPLICABLE | Calculated | Personal | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 10 | Append-only view/activity history. |
| ENT-15 | Employer / client organisation | id, company_name, locations, tax_reg_id, verification_status, parent_org_id, account_admin_id, status | NOT APPLICABLE | User entry | Sensitive | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 6 | Contains tax/registration identifiers (Sensitive). |
| ENT-16 | Recruiter mapping | id, recruiter_id, organisation_id, effective_from, effective_to | NOT APPLICABLE | User entry | Internal | STATED | p. 3, Sec 4; p. 6, Sec 7; p. 8, Sec 7 B34 | Owning module: Organisation and account. |
| ENT-17 | Job requirement | id, organisation_id, job_category, positions, salary_min, salary_max, publish_state, status, open_to_consultants | NOT APPLICABLE | User entry | Public | STATED | p. 2, Sec 2; p. 3, Sec 4 | Salary check constraint min <= max. |
| ENT-18 | Questionnaire | id, job_requirement_id, questions | NOT APPLICABLE | User entry | Internal | STATED | p. 2, Sec 2; p. 6, Sec 7 | Attached to job requirements. |
| ENT-19 | Application | id, job_requirement_id, candidate_id, stage_code, applied_at | applied, shortlisted, interviewed, offered, joined, rejected | User entry | Personal | STATED | p. 3, Sec 4 | Full pipeline stages stated. |
| ENT-20 | Shortlist and bookmark | id, actor_id, candidate_id, job_requirement_id, timestamp | NOT APPLICABLE | User entry | Internal | STATED | p. 3, Sec 4; p. 6, Sec 7 | History preserved. |
| ENT-21 | Sourcing and consultant request | id, job_requirement_id, consultant_id, decision_status | NOT APPLICABLE | User entry | Internal | STATED | p. 3, Sec 4; p. 6, Sec 7 | Open to consultants only. |
| ENT-22 | Bulk outreach batch and recipient | id, batch_id, actor_id, candidate_id, status | NOT APPLICABLE | User entry | Personal | STATED | p. 2, Sec 2; p. 6, Sec 7; p. 9, Sec 7 B37 | Links recipient to candidate. |
| ENT-23 | Gig worker profile | id, candidate_id, availability, service_offerings, charge_rate, currency_code | NOT APPLICABLE | User entry | Personal | STATED | p. 2, Sec 2; p. 3, Sec 4 | Separate from permanent/temporary candidate profile. |
| ENT-24 | Gig request | id, requester_id, start_date, end_date, pricing_type, price, currency_code | NOT APPLICABLE | User entry | Public | STATED | p. 2, Sec 2; p. 3, Sec 4 | Fixed or rate-based price; date check constraint. |
| ENT-25 | Gig application and assignment | id, gig_request_id, gig_worker_id, status, handoff_reference | NOT APPLICABLE | User entry | Personal | STATED | p. 2, Sec 2; p. 3, Sec 4; p. 5, Sec 6 | Handoff reference links to external fulfilment system. |
| ENT-26 | Gig rating, list, and earnings reference | id, gig_worker_id, requester_id, list_type, rating, estimated_earnings, total_earnings, projected_earnings | NOT APPLICABLE | External system | Internal | STATED | p. 2, Sec 2; p. 3, Sec 4 | Favourites/blacklists, ratings, external earnings. |
| ENT-27 | Licence and seat allocation | id, licence_id, max_users, max_devices_per_user, user_id | NOT APPLICABLE | User entry | Internal | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 9 | Positive integer check constraints. |
| ENT-28 | Registered device and active session | id, user_id, device_identifier, start_time, last_activity_time, end_time, revoked_at | NOT APPLICABLE | Calculated | Personal | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 9 | Tracks active sessions and login/revocation history. |
| ENT-29 | Subscription and plan | id, licence_id, plan_id, period_start, period_end, status, entitlements | NOT APPLICABLE | User entry | Internal | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 10 | Non-overlapping periods per licence. |
| ENT-30 | Payment order, invoice, refund, and wallet ledger | id, wallet_id, payment_ref, amount, currency_code, status, original_entry_id | NOT APPLICABLE | External system | Sensitive | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 6 & 10 | Append-only ledger; no raw card/bank data. |
| ENT-31 | Profile download history | id, actor_id, candidate_id, timestamp, credit_deduction | NOT APPLICABLE | Calculated | Personal | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 10 | Append-only. |
| ENT-32 | Notification, delivery, and preference | id, user_id, channel, preference_type, delivery_status, language_code | NOT APPLICABLE | User entry | Personal | STATED | p. 3, Sec 4; p. 5, Sec 6; p. 6, Sec 7 | High-volume delivery write path. |
| ENT-33 | Community post, reaction, support ticket, FAQ, and referral | id, user_id, post_id, ticket_status, referral_code | NOT APPLICABLE | User entry | Internal | STATED | p. 3, Sec 4; p. 6, Sec 7 | Tier 2 expected domains. |
| ENT-34 | Analytics star schema | dimensions, facts, KPI aggregates | NOT APPLICABLE | Calculated | Internal | STATED | p. 6, Sec 7; p. 10, Sec 7 B49 | Prefixed to separate from transactional tables. |
| ENT-35 | Tier 3 reference data | salary benchmarks, company ratings, trending jobs, dashboard aggregates, feature flags | NOT APPLICABLE | External system | Public | STATED | p. 3, Sec 4; p. 5, Sec 6; p. 6, Sec 7 | Optional; source attribution and refresh date required. |

#### Relationships (F5.3)

| From | Relationship | To | Source |
| --- | --- | --- | --- |
| ENT-01 | One to many | ENT-02 | p. 10, Sec 7 B53 |
| ENT-01 | Many to many | ENT-03 | p. 8, Sec 7 B27 |
| ENT-01 | One to many | ENT-04 | p. 10, Sec 7 B53 |
| ENT-01 | One to many | ENT-05 | p. 10, Sec 7 B53 |
| ENT-01 | One to many | ENT-07 | p. 10, Sec 7 B53 |
| ENT-01 | One to one | ENT-10 | p. 3, Sec 4 |
| ENT-01 | One to many | ENT-28 | p. 9, Sec 7 B39 |
| ENT-01 | One to many | ENT-32 | p. 10, Sec 7 B51 |
| ENT-10 | One to many | ENT-11 | p. 3, Sec 4 |
| ENT-10 | One to many | ENT-12 | p. 3, Sec 4 |
| ENT-10 | One to many | ENT-13 | p. 3, Sec 4 |
| ENT-10 | One to many | ENT-14 | p. 3, Sec 4 |
| ENT-10 | One to one | ENT-23 | p. 2, Sec 2 |
| ENT-15 | One to many | ENT-15 | p. 8, Sec 7 B28 |
| ENT-15 | One to many | ENT-16 | p. 8, Sec 7 B28 |
| ENT-15 | One to many | ENT-17 | p. 3, Sec 4 |
| ENT-17 | One to many | ENT-18 | p. 2, Sec 2 |
| ENT-17 | One to many | ENT-19 | p. 3, Sec 4 |
| ENT-10 | One to many | ENT-19 | p. 3, Sec 4 |
| ENT-17 | One to many | ENT-21 | p. 9, Sec 7 B40 |
| ENT-22 | Many to many | ENT-10 | p. 9, Sec 7 B40 |
| ENT-24 | One to many | ENT-25 | p. 8, Sec 7 B29 |
| ENT-23 | One to many | ENT-25 | p. 8, Sec 7 B29 |
| ENT-25 | One to many | ENT-26 | p. 8, Sec 7 B29 |
| ENT-27 | Many to many | ENT-01 | p. 9, Sec 7 B39 |
| ENT-29 | One to one | ENT-27 | p. 9, Sec 7 B41 |
| ENT-30 | Many to one | ENT-29 | p. 9, Sec 7 B41 |
| ENT-33 | One to many | ENT-33 | p. 10, Sec 7 B51 |

## 4. Non-functional requirements

### 4.1 Scalability (N1)

| ID | Sub-parameter | Target and unit | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SCA-01 | N1.1 Total users | NOT STATED | Whole system | NOT STATED | p. 2, Sec 1; p. 5, Sec 6 | 10M candidate profiles is data volume, not total registered users including other roles (GAP-08). |
| NFR-SCA-02 | N1.2 Peak users | NOT STATED | Whole system | NOT STATED | p. 5, Sec 6 | Missing from docket (GAP-09). |
| NFR-SCA-03 | N1.3 Data volume | Full-scale target: 10 million candidate profiles, 1 million job requirements, 100 million applications. Laptop-scale seed: 1 million candidate profiles, 100,000 job requirements, 5 million applications. | Whole system | STATED | p. 2, Sec 1; p. 5, Sec 6; p. 11, Sec 7 B60–B61 & B74 | Exact figures copied from source. |
| NFR-SCA-04 | N1.4 Growth | NOT STATED | Whole system | NOT STATED | p. 5, Sec 6 | Annual growth % not stated (GAP-10). |
| NFR-SCA-05 | N1.5 Response time | NOT STATED | Whole system | NOT STATED | p. 11, Sec 7 B70 | References p50/p95/p99 method in missing Section 10 (GAP-11, GAP-30). |
| NFR-SCA-06 | N1.6 Availability | NOT STATED | Whole system | NOT STATED | p. 5, Sec 6 | Monthly uptime % not stated (GAP-12). |

### 4.2 Compliance (N2)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-CMP-01 | N2.1 Law or standard | NOT STATED | Whole system | NOT STATED | p. 4, Sec 5 | No law, regulation, or standard named (GAP-13). |
| NFR-CMP-02 | N2.2 Obligation | NOT STATED | Whole system | NOT STATED | p. 4, Sec 5 | No legal obligation named (GAP-14). |
| NFR-CMP-03 | N2.3 Consent | Consent records must be stored per user; purpose and withdrawal mechanism are NOT STATED | MOD-04 | STATED | p. 3, Sec 4; p. 6, Sec 7; p. 10, Sec 7 B50 | Purpose and withdrawal gap tracked in GAP-15. |
| NFR-CMP-04 | N2.4 Data retention | Retention rules for candidate data (deletion on request and on inactivity) must be stated per entity; exact durations are NOT STATED | Whole system | STATED | p. 4, Sec 5 Rule 4 | Duration gap tracked in GAP-16. |
| NFR-CMP-05 | N2.5 Data location | NOT STATED | Whole system | NOT STATED | p. 4, Sec 5 | No country/region specified (GAP-17). |
| NFR-CMP-06 | N2.6 Audit evidence | Append-only audit trail of every sensitive action, device/session revocation records, and access/audit test results | MOD-04 | STATED | p. 2, Sec 3; p. 4, Sec 5 Rule 4 & 9; p. 11, Sec 7 B79 | Required for security design note and Gate 2 review. |

### 4.3 Security (N3)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SEC-01 | N3.1 Sign-in | Password | Whole system | STATED | p. 3, Sec 4; p. 11, Sec 7 B78 | Password hashing cited; OTP, SSO, MFA NOT STATED (GAP-18). |
| NFR-SEC-02 | N3.2 Access control | By role | Whole system | STATED | p. 2, Sec 3; p. 8, Sec 7 B33; p. 11, Sec 7 B78 | Enforced in database or access layer. |
| NFR-SEC-03 | N3.3 Encryption | NOT STATED | Whole system | NOT STATED | p. 4, Sec 5 Rule 6; p. 11, Sec 7 B75–B77 | In transit vs at rest not stated; participants choose encryption, tokenisation, or masking (GAP-19). |
| NFR-SEC-04 | N3.4 Audit log | Every sensitive action, device/session revocation, attempts to exceed device limit, and external boundary exchanges | Whole system | STATED | p. 2, Sec 3; p. 4, Sec 5 Rule 9; p. 5, Sec 6 | Append-only. |
| NFR-SEC-05 | N3.5 Threat protection | Threat model covering access control by role, audit trail, password hashing, and session controls; access and audit tests | Whole system | STATED | p. 11, Sec 7 B78–B79 | Specific attacks to block/penetration tests NOT STATED (GAP-20). |
| NFR-SEC-06 | N3.6 Backup and recovery | NOT STATED | Whole system | NOT STATED | p. 11, Sec 7 B80 | References RTO in missing Section 10; RPO/RTO values missing (GAP-21, GAP-30). |

### 4.4 User experience (N4)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-UX-01 | N4.1 Devices | NOT STATED | Whole system | NOT STATED | p. 2, Sec 1 | UI is out of scope; target devices not stated (GAP-22). |
| NFR-UX-02 | N4.2 Accessibility | NOT STATED | Whole system | NOT STATED | p. 2, Sec 1 | WCAG level not stated (GAP-23). |
| NFR-UX-03 | N4.3 Languages | Multilingual UI data support in UTF-8 end to end with translation table and default-language fallback; specific language list NOT STATED | MOD-01 | STATED | p. 2, Sec 1; p. 4, Sec 5 Rule 7 | Language list gap tracked in GAP-24. |
| NFR-UX-04 | N4.4 Ease of use | NOT STATED | Whole system | NOT STATED | p. 2, Sec 1 | Seconds/clicks not stated (GAP-25). |
| NFR-UX-05 | N4.5 Notifications | Notifications and job alerts via email, SMS, and messaging app | MOD-10 | STATED | p. 2, Sec 2; p. 5, Sec 6 | Delivery status stored without retaining bodies longer than required for audit. |
| NFR-UX-06 | N4.6 Error help | NOT APPLICABLE | Whole system | NOT APPLICABLE | p. 2, Sec 1 | Building the user interface is explicitly out of scope. Not counted in Q16. |

### 4.5 Multi-tenancy (N5)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-MT-01 | N5.1 Tenancy needed | Yes | Whole system | INFERRED | p. 2, Sec 3; p. 3, Sec 4; p. 6, Sec 7 | Inferred from multiple employer/client organisations, account admins, licences, and company-scoped recruiter access; term "tenant" is not explicitly used (GAP-26). |
| NFR-MT-02 | N5.2 Tenant | Employer or client organisation / account | Whole system | INFERRED | p. 3, Sec 4; p. 6, Sec 7 | Inferred tenant boundary; confirm with stakeholders (GAP-26). |
| NFR-MT-03 | N5.3 Data separation | NOT STATED | Whole system | NOT STATED | p. 4, Sec 5 | Shared tables vs separate schemas vs separate databases not stated (GAP-26). |
| NFR-MT-04 | N5.4 Tenant settings | NOT STATED | Whole system | NOT STATED | p. 3, Sec 4 | Configurable settings per tenant not stated (GAP-27). |
| NFR-MT-05 | N5.5 Tenant administrator | Account Admin | MOD-05 | INFERRED | p. 2, Sec 3; p. 3, Sec 4; p. 6, Sec 7 | Inferred role mapping; exact admin capabilities NOT STATED (GAP-28). |
| NFR-MT-06 | N5.6 Tenant limits | Maximum users per licence and maximum devices per user (numeric values NOT STATED) | MOD-07 | STATED | p. 3, Sec 4; p. 4, Sec 5 Rule 9 | Numeric limits gap tracked in GAP-29. |

## 5. Links

| Feature | Business requirement it meets | Business rules that control it | Entities it uses |
| --- | --- | --- | --- |
| FEA-01 | BRQ-01, BRQ-04 | BR-19 | ENT-08, ENT-09 |
| FEA-02 | BRQ-01, BRQ-02 | BR-07, BR-11, BR-12 | ENT-01, ENT-02, ENT-28 |
| FEA-03 | BRQ-01, BRQ-02, BRQ-05 | BR-10, BR-19 | ENT-10, ENT-12 |
| FEA-04 | BRQ-02, BRQ-05 | NONE | ENT-11 |
| FEA-05 | BRQ-02, BRQ-05 | NONE | ENT-13 |
| FEA-06 | BRQ-02, BRQ-03 | BR-18 | ENT-13, ENT-14 |
| FEA-07 | BRQ-01, BRQ-05 | BR-07, BR-12 | ENT-15 |
| FEA-08 | BRQ-03 | BR-08, BR-19 | ENT-15, ENT-16 |
| FEA-09 | BRQ-01, BRQ-03, BRQ-04 | BR-08, BR-09, BR-19, BR-20 | ENT-17 |
| FEA-10 | BRQ-01, BRQ-03 | NONE | ENT-18 |
| FEA-11 | BRQ-02, BRQ-04 | BR-10 | ENT-17, ENT-19 |
| FEA-12 | BRQ-01, BRQ-03, BRQ-04 | BR-08, BR-10 | ENT-19 |
| FEA-13 | BRQ-03 | BR-08, BR-10 | ENT-20 |
| FEA-14 | BRQ-03 | BR-08, BR-10, BR-11 | ENT-22 |
| FEA-15 | BRQ-03 | BR-09 | ENT-21 |
| FEA-16 | BRQ-02 | BR-07, BR-10 | ENT-07 |
| FEA-17 | BRQ-01, BRQ-03 | BR-07, BR-12, BR-13 | ENT-01, ENT-02, ENT-03, ENT-04, ENT-05, ENT-06 |
| FEA-18 | BRQ-01, BRQ-05 | BR-02 | ENT-23 |
| FEA-19 | BRQ-01, BRQ-03 | BR-01, BR-03, BR-06, BR-19 | ENT-24, ENT-25 |
| FEA-20 | BRQ-03 | BR-04, BR-05 | ENT-26 |
| FEA-21 | BRQ-04 | BR-12, BR-16, BR-17 | ENT-27, ENT-28 |
| FEA-22 | BRQ-04 | BR-15, BR-19 | ENT-29 |
| FEA-23 | BRQ-04 | BR-12, BR-14 | ENT-30 |
| FEA-24 | BRQ-03 | BR-18 | ENT-31 |
| FEA-25 | BRQ-02 | NONE | ENT-32 |
| FEA-26 | BRQ-02 | NONE | ENT-33 |
| FEA-27 | BRQ-03, BRQ-04 | NONE | ENT-34 |
| FEA-28 | BRQ-05 | NONE | ENT-35 |

| Obligation | Entities covered |
| --- | --- |
| NOT APPLICABLE | NOT APPLICABLE |

*(No compliance obligation NFR-CMP-02 is stated in the source; tracked in GAP-14.)*

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| GAP-01 | NOT STATED | Sec 1, Source document version | What is the version of the Talentra docket? | NOT STATED | NOT STATED |
| GAP-02 | NOT STATED | Sec 1, Source document date | What is the publication date of the Talentra docket? | NOT STATED | NOT STATED |
| GAP-03 | NOT STATED | BRQ-01 | What numeric target confirms legacy consolidation is complete? | NOT STATED | NOT STATED |
| GAP-04 | NOT STATED | BRQ-02 | What percentage target defines improved candidate retention? | NOT STATED | NOT STATED |
| GAP-05 | NOT STATED | BRQ-03 | What measurable criterion confirms a single view of the hiring pipeline? | NOT STATED | NOT STATED |
| GAP-06 | NOT STATED | Sec 3.2, Permissions | What are the exact CRUD permissions for every role (especially Super Admin, Admin, Account Admin, Guest, TPO) on every feature? | NOT STATED | NOT STATED |
| GAP-07 | NOT STATED | WF-01 to WF-11 | What failure/exception handling is required for each workflow step and external boundary outage? | NOT STATED | NOT STATED |
| GAP-08 | NOT STATED | NFR-SCA-01 | What is the expected total number of registered users across all roles? | NOT STATED | NOT STATED |
| GAP-09 | NOT STATED | NFR-SCA-02 | What is the expected number of peak concurrent users? | NOT STATED | NOT STATED |
| GAP-10 | NOT STATED | NFR-SCA-04 | What is the expected annual data growth percentage? | NOT STATED | NOT STATED |
| GAP-11 | NOT STATED | NFR-SCA-05 | What is the maximum acceptable response time (seconds) at peak load? | NOT STATED | NOT STATED |
| GAP-12 | NOT STATED | NFR-SCA-06 | What monthly availability percentage is required? | NOT STATED | NOT STATED |
| GAP-13 | NOT STATED | NFR-CMP-01 | Which laws, regulations, or standards apply to Talentra? | NOT STATED | NOT STATED |
| GAP-14 | NOT STATED | NFR-CMP-02 | What specific compliance obligations must the system satisfy? | NOT STATED | NOT STATED |
| GAP-15 | NOT STATED | NFR-CMP-03 | What are the consent purposes and how can users withdraw consent? | NOT STATED | NOT STATED |
| GAP-16 | NOT STATED | NFR-CMP-04 | What are the exact data retention durations (months/years) and post-retention actions per entity? | NOT STATED | NOT STATED |
| GAP-17 | NOT STATED | NFR-CMP-05 | In which country or region must data reside? | NOT STATED | NOT STATED |
| GAP-18 | NOT STATED | NFR-SEC-01 | Are one-time codes, single sign-on, or multi-factor authentication required in addition to password? | NOT STATED | NOT STATED |
| GAP-19 | NOT STATED | NFR-SEC-03 | Must encryption apply in transit, at rest, or both, and which data elements require encryption vs tokenisation vs masking? | NOT STATED | NOT STATED |
| GAP-20 | NOT STATED | NFR-SEC-05 | Which specific attacks must be blocked and what security tests must be run? | NOT STATED | NOT STATED |
| GAP-21 | NOT STATED | NFR-SEC-06 | What are the required RPO (hours of data loss) and RTO (hours of downtime)? | NOT STATED | NOT STATED |
| GAP-22 | NOT STATED | NFR-UX-01 | Which client devices (Web, Mobile, Tablet) must be supported? | NOT STATED | NOT STATED |
| GAP-23 | NOT STATED | NFR-UX-02 | Which WCAG accessibility level (A, AA, AAA) is required? | NOT STATED | NOT STATED |
| GAP-24 | NOT STATED | NFR-UX-03 | Which specific UI languages must be supported? | NOT STATED | NOT STATED |
| GAP-25 | NOT STATED | NFR-UX-04 | Are there seconds or click targets for completing main tasks? | NOT STATED | NOT STATED |
| GAP-26 | NOT STATED | NFR-MT-01, NFR-MT-02, NFR-MT-03 | Is multi-tenancy required per employer/client organisation, and should data use shared tables, separate schemas, or separate databases? | NOT STATED | NOT STATED |
| GAP-27 | NOT STATED | NFR-MT-04 | Which settings can each tenant/organisation configure independently? | NOT STATED | NOT STATED |
| GAP-28 | NOT STATED | NFR-MT-05 | What exact actions can an Account Admin perform within their organisation? | NOT STATED | NOT STATED |
| GAP-29 | NOT STATED | NFR-MT-06 | What are the exact numeric limits for users per licence, devices per user, storage, or usage? | NOT STATED | NOT STATED |
| GAP-30 | NOT STATED | p. 2, p. 6, p. 11 | Where are Sections 8 (KPIs), 10 (latency method and RTO), and 12 (laptop loading notes) referenced in the docket? | NOT STATED | NOT STATED |
| GAP-31 | CONFLICTING | p. 6, Sec 7 (Modules text vs table) | Text states "Six are individual modules", but the table lists 8 individual modules (2 Phase 2, 6 Phase 3) for 11 total; which count is authoritative? | NOT STATED | NOT STATED |
| GAP-32 | CONFLICTING | p. 6–10, Sec 7 (Modules table vs Phases 1–4) | Master data is omitted from Phase 1 text (p. 7); Gig marketplace is Phase 3 (p. 6) vs Phase 2 (p. 8); Notifications and Analytics are Individual Phase 3 (p. 6) vs Team Phase 4 (p. 10). Which plan is authoritative? | NOT STATED | NOT STATED |

*(Note: NONE entries in Section 5 for business rules on FEA-04, FEA-05, FEA-10, FEA-25, FEA-26, FEA-27, FEA-28 indicate no explicit business rule was stated in the source for those features; they are not separate gaps beyond the general design specification.)*

## 7. Text left out

| Source | What it covers | Why it was left out |
| --- | --- | --- |
| p. 1, Title page | Duration (2 days), team size (3 to 5), DB engine preference (PostgreSQL or MySQL), confidentiality notice | Project logistics and technology preference, not a system requirement. |
| p. 2, Sec 1 (Scope) | Out-of-scope items: UI build, live external service integration, loading 10M profiles on a laptop, ETL/data migration | Explicitly out of scope for this document. |
| p. 2, Sec 1 (Scope) | Panel defence, seed data generation, performance validation | Hackathon deliverable/process instructions, not product requirements. |
| p. 2, Sec 2 (Gig Work) | Design choice guidance on shared vs separate gig model and justification trade-offs | Design preference/instruction, not a functional requirement. |
| p. 2, Sec 2 (Workflows) | Note stating participants decide central vs secondary workflows | Hackathon evaluation guidance, not a product requirement. |
| p. 2, Sec 3 (Actors) | Sub-roles inside an employer organisation (separate posting, interviewing, pipeline roles) | Explicitly out of scope for this version. |
| p. 3, Sec 4 (Benchmark) | Instructions to compare coverage against Naukri, Monster, LinkedIn | Hackathon analysis instruction (goal retained as BRQ-05). |
| p. 4, Sec 5 (Rule groups 1, 2, 3, 5, 8) | Naming conventions (snake_case, singular nouns, idx_/uq_), surrogate key types, standard column domains, nullability justification, physical object naming, compliance check table | Database design conventions and technical standards, not user/functional requirements. |
| p. 5, Sec 6 (Environment & Sizing) | Laptop hardware specs (16–32 GB RAM, 8 cores, 512 GB SSD, Docker), extrapolation method, optional cloud credit | Hackathon environment and performance-testing logistics. |
| p. 6–11, Sec 7 (Milestones & Backlogs) | B1–B82 hackathon backlog schedule, task ownership (Team, Member A/B/C), Gate 2 sign-off | Project schedule/delivery plan, not product requirements (conflicts noted in GAP-31 and GAP-32). |
| p. 12 | "Good luck" closing message | Non-requirement closing text. |

## 8. Words and short forms

| Term | Meaning in this project |
| --- | --- |
| E.164 | Standard international phone number format with country code. |
| ETL | Extract, Transform, and Load (data migration process, out of scope). |
| FAQ | Frequently Asked Questions. |
| KPI | Key Performance Indicator (referenced in missing Section 8). |
| OSG | Output Schema Graph. |
| PII | Personally Identifiable Information requiring encryption, tokenisation, or masking. |
| p50 / p95 / p99 | Latency percentiles used to measure query performance. |
| RPO / RTO | Recovery Point Objective / Recovery Time Objective (RTO referenced in missing Section 10). |
| SMS | Short Message Service notification channel. |
| TPO | Placement Officer (campus/placement actor). |
| UI | User Interface. |
| UTF-8 | Character encoding standard required end to end for all text. |

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-12-30 | First version | 189 items added (Q1–Q12), 0 laws/standards (Q18), 32 gaps added (Q23) | Initial OSG extraction from Talentra-Database-Design-Hackathon-Docket.pdf | Gemini Helium (Medium), trial_1 |
