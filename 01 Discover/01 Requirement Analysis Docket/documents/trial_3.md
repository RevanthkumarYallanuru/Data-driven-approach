# Requirement analysis: Talentra

## 1. Document details

| Detail | Value |
| --- | --- |
| Project | Talentra |
| Source document | Talentra-Database-Design-Hackathon-Docket.pdf, version NOT STATED, date NOT STATED |
| OSG version used | NOT STATED (template dated Dec 29, 2026) |
| Prepared by | Gemini Helium (Medium), trial_3 |
| Reviewed by | NOT REVIEWED |
| Document version | 1.0 |

## 2. Requirement in numbers

Talentra is an operational and analytical job search and demand management platform serving candidates, employers, recruiters, consultants, placement officers, and administrators across gig work, staffing, permanent, apprentice, campus, and remote workforce categories. It must support transactional workflows and analytics at a full-scale target of 10 million candidate profiles, 1 million job requirements, and 100 million applications. The biggest gap is that the docket omits several critical non-functional targets and referenced sections (Sections 8, 10, and 12 are missing, leaving peak load, latency, availability, RPO/RTO, compliance laws, data retention durations, and data residency undefined), and contains internal inconsistencies in module count, Gig marketplace phase placement, and Core Workflow vs. Tier 2 priority.

| ID | Count | Number |
| --- | --- | --- |
| Q1 | Modules | 11 |
| Q2 | Sub-modules | 0 |
| Q3 | Features | 36 |
| Q4 | Functional requirements | 36 |
| Q5 | Stakeholders | 7 |
| Q6 | Actors | 20 |
| Q7 | Roles | 9 |
| Q8 | Workflows | 11 |
| Q9 | Business requirements | 6 |
| Q10 | Business rules | 21 |
| Q11 | Data entities | 43 |
| Q12 | Non-functional requirements (Q13 to Q17 added) | 18 |
| Q13 | Scalability requirements | 2 |
| Q14 | Compliance requirements | 4 |
| Q15 | Security requirements | 5 |
| Q16 | User experience requirements | 2 |
| Q17 | Multi-tenancy requirements | 5 |
| Q18 | Laws and standards | 0 |
| Q19 | Total items (Q1 to Q12 added) | 218 |
| Q20 | Items STATED | 206 |
| Q21 | Items INFERRED | 5 |
| Q22 | Items CONFLICTING | 7 |
| Q23 | Open gaps | 29 |

## 3. Functional requirements

### 3.1 Modules and features (F1)

#### Modules and sub-modules (F1.1, F1.2)

| ID | Name | Belongs to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| MOD-01 | Master data | Whole system | STATED | p. 3, p. 6 (Section 7) | Common module (Phase 1) |
| MOD-02 | Profile | Whole system | STATED | p. 2, p. 3, p. 6 (Section 7) | Common module (Phase 1) |
| MOD-03 | Jobs and Applications | Whole system | STATED | p. 2, p. 3, p. 6 (Section 7) | Common module (Phase 1) |
| MOD-04 | Administration | Whole system | STATED | p. 2, p. 3, p. 6, p. 8 (Section 7) | Individual module (Phase 2) |
| MOD-05 | Organisation and account | Whole system | STATED | p. 2, p. 3, p. 6, p. 8 (Section 7) | Individual module (Phase 2) |
| MOD-06 | Gig marketplace | Whole system | CONFLICTING | p. 2, p. 3, p. 6, p. 8 (Section 7) | Listed as Individual (Phase 3) in the Modules table on p. 6, but placed under Phase 2 on p. 8. See GAP-25. |
| MOD-07 | Licences, seats, devices and sessions | Whole system | STATED | p. 3, p. 4, p. 6, p. 9 (Section 7) | Individual module (Phase 3) |
| MOD-08 | Sourcing and consultant requests | Whole system | STATED | p. 2, p. 3, p. 6, p. 9 (Section 7) | Individual module (Phase 3) |
| MOD-09 | Subscriptions, wallet, payments and download history | Whole system | STATED | p. 2, p. 3, p. 4, p. 6, p. 9 (Section 7) | Individual module (Phase 3) |
| MOD-10 | Notifications, preferences and community | Whole system | STATED | p. 2, p. 3, p. 6, p. 10 (Section 7) | Individual module (Phase 3) |
| MOD-11 | Analytics layer and reporting marts | Whole system | STATED | p. 2, p. 6, p. 10 (Section 7) | Individual module (Phase 3) |

#### Features (F1.3)

| ID | Feature | Module | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| FEA-01 | Manage reference and lookup data | MOD-01 | STATED | p. 3, p. 4, p. 6 | Cities, states, countries, skills, qualifications, industries, job roles, employment/work types, languages, enumeration codes |
| FEA-02 | Manage multilingual UI translation keys | MOD-01 | STATED | p. 2, p. 4 (Rule group 3, 7), p. 6 | UI strings keyed per language with fallback |
| FEA-03 | Build and update candidate profile | MOD-02 | STATED | p. 2, p. 3, p. 6 | Personal details, contact, education, work experience, skills, languages, profile projects |
| FEA-04 | Create and manage resume versions and templates | MOD-02 | CONFLICTING | p. 2, p. 3, p. 6 | Listed in Section 2 "Core Workflows the Database Must Support" (p. 2), but classified as Tier 2 expected domain in Section 4 (p. 3). See GAP-26. |
| FEA-05 | Complete self-assessments and track scores | MOD-02 | CONFLICTING | p. 2, p. 3, p. 6 | Listed in Section 2 "Core Workflows the Database Must Support" (p. 2), but classified as Tier 2 expected domain in Section 4 (p. 3). See GAP-26. |
| FEA-06 | Track course enrolments, referrals, bookmarks, views, and activity | MOD-02 | STATED | p. 3, p. 6 | Tier 2 expected domains assigned to Profile module |
| FEA-07 | Track profile completion score | MOD-02 | STATED | p. 3, p. 6 | Tier 2 expected domain |
| FEA-08 | Post and manage job requirements | MOD-03 | STATED | p. 2, p. 3, p. 6 | Covers general/professional staffing, permanent, apprentice, campus/fresher, managed remote workforce |
| FEA-09 | Create questionnaires attached to job requirements | MOD-03 | STATED | p. 2, p. 6 | Core workflow |
| FEA-10 | Search jobs and submit applications | MOD-03 | STATED | p. 2, p. 3, p. 6 | Candidate job search and application history |
| FEA-11 | Track and update application pipeline status | MOD-03 | STATED | p. 2, p. 3, p. 6 | Applied, shortlisted, interviewed, offered, joined, rejected |
| FEA-12 | Register, authenticate, and manage user accounts and roles | MOD-04 | STATED | p. 2, p. 3, p. 6, p. 8 | Users, credentials, roles, permissions, identity sessions |
| FEA-13 | Manage user consent records | MOD-04 | STATED | p. 3, p. 6, p. 10 | Tier 1 mandatory domain |
| FEA-14 | Manage user and company blocking lists | MOD-04 | STATED | p. 2, p. 3, p. 6, p. 10 | Candidates can block employers, recruiters, or consultants |
| FEA-15 | Record and review audit trail and system errors | MOD-04 | STATED | p. 2, p. 3, p. 4, p. 6, p. 10 | Append-only audit trail of sensitive actions and system errors |
| FEA-16 | Register and verify employer and client organisations | MOD-05 | STATED | p. 2, p. 3, p. 5, p. 6, p. 8 | Company details, locations, tax/registration identifiers, verification status |
| FEA-17 | Manage organisation hierarchy, account admins, and recruiter mapping | MOD-05 | STATED | p. 3, p. 6, p. 8 | Effective-dated recruiter mapping |
| FEA-18 | Create and manage gig worker profiles and availability | MOD-06 | STATED | p. 2, p. 3, p. 6, p. 8 | Separate from permanent/temporary candidate profiles |
| FEA-19 | Post gig requests and manage gig applications | MOD-06 | STATED | p. 2, p. 3, p. 6, p. 8 | Start/end windows, fixed or rate-based price, one-way applications |
| FEA-20 | Manage gig favourite lists and blacklists | MOD-06 | STATED | p. 2, p. 3, p. 6 | Maintained by requesters |
| FEA-21 | Reconcile external gig fulfilment handoffs and earnings | MOD-06 | STATED | p. 2, p. 3, p. 5, p. 6, p. 8 | Stores handoff reference, status, and estimated/total/projected earnings references |
| FEA-22 | Rate completed gigs | MOD-06 | STATED | p. 2, p. 3, p. 6, p. 8 | Requesters rate completed gigs |
| FEA-23 | Manage subscription licences and seat allocation | MOD-07 | STATED | p. 3, p. 4, p. 6, p. 9 | Max users per licence and max devices per user |
| FEA-24 | Register devices and enforce active session limits | MOD-07 | STATED | p. 3, p. 4, p. 6, p. 9 | Device registration, active sessions, login history, limit enforcement |
| FEA-25 | Revoke devices and active sessions | MOD-07 | STATED | p. 4, p. 6, p. 9 | Auditable revocation events |
| FEA-26 | Source candidates and run bulk outreach | MOD-08 | STATED | p. 2, p. 6, p. 9 | Outreach batches, recipients, sourcing shortlists |
| FEA-27 | Submit, accept, or decline consultant sourcing requests | MOD-08 | STATED | p. 2, p. 3, p. 6, p. 9 | Restricted to job requirements open to consultants |
| FEA-28 | Manage subscription plans, renewals, and cancellations | MOD-09 | STATED | p. 3, p. 4, p. 6, p. 9 | Plans, periods, entitlements, non-overlapping periods |
| FEA-29 | Process payments, invoices, and refunds | MOD-09 | STATED | p. 3, p. 5, p. 6, p. 9 | Payment orders, status, invoices, refunds, gateway reference |
| FEA-30 | Recharge wallet and consume credits | MOD-09 | STATED | p. 2, p. 3, p. 4, p. 6, p. 9 | Postings, profile downloads, outreach; append-only wallet ledger |
| FEA-31 | Record candidate profile download history | MOD-09 | STATED | p. 3, p. 4, p. 6, p. 9 | Tracks actor, subject, timestamp, and credit deduction |
| FEA-32 | Manage notification, job alert, language, and privacy preferences | MOD-10 | STATED | p. 2, p. 3, p. 6, p. 10 | Tier 1 mandatory domain |
| FEA-33 | Send and track notifications and job alerts | MOD-10 | STATED | p. 2, p. 5, p. 6, p. 10 | Delivery status across email, SMS, messaging app |
| FEA-34 | Manage community posts and reactions | MOD-10 | STATED | p. 3, p. 6, p. 10 | Tier 2 expected domain |
| FEA-35 | Submit and manage support tickets and FAQs | MOD-10 | CONFLICTING | p. 2, p. 3, p. 6, p. 10 | Listed in Section 2 "Core Workflows the Database Must Support" (p. 2), but classified as Tier 2 expected domain in Section 4 (p. 3). See GAP-26. |
| FEA-36 | Provide analytical reporting marts and KPI aggregates | MOD-11 | STATED | p. 2, p. 6, p. 10 | Star schema, dimensions, facts, aggregates (KPI list in missing Section 8) |

#### Functional requirements (F1.4, F1.5, F1.6)

| ID | Feature | The system shall | Priority | Acceptance criterion | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-01 | FEA-01 | Store reference master data and enumerations with code, display name per UI language, active flag, and sort order. | Must | No enumeration uses free-text values; lookup rows are populated for all reference types. | STATED | p. 3, p. 4 (Rule group 3), p. 6 | NOT APPLICABLE |
| FR-02 | FEA-02 | Store UI labels as keys with per-language translations in UTF-8 and a defined fallback to the default language. | Must | Translation table returns one row per key and language; keys are never displayed directly to users. | STATED | p. 4 (Rule group 3, 7), p. 6 | NOT APPLICABLE |
| FR-03 | FEA-03 | Allow candidates to create and update profiles including personal/contact details, education, work experience, skills, languages, and projects. | Must | All Tier 1 candidate profile domains are stored with UTF-8 support and audit columns. | STATED | p. 2, p. 3, p. 6 | NOT APPLICABLE |
| FR-04 | FEA-04 | Store candidate resume versions and templates. | Should | Multiple resume versions and template references can be associated with a candidate profile. | CONFLICTING | p. 2, p. 3, p. 6 | Priority conflicts between Section 2 Core Workflows (Must) and Section 4 Tier 2 (Should). See GAP-26. |
| FR-05 | FEA-05 | Record candidate self-assessments and assessment scores. | Should | Assessment entries and scores link to the candidate profile. | CONFLICTING | p. 2, p. 3, p. 6 | Priority conflicts between Section 2 Core Workflows (Must) and Section 4 Tier 2 (Should). See GAP-26. |
| FR-06 | FEA-06 | Record course enrolments, referral events, employer/recruiter shortlists and bookmarks, profile view history, and candidate activity log events. | Should | Profile view history records viewer, candidate, and timestamp; activity log captures login, profile update, and resume download events. | STATED | p. 3, p. 6, p. 10 | Tier 2 expected domain |
| FR-07 | FEA-07 | Store and track candidate profile completion scores. | Should | Completion score is stored for each candidate profile. | STATED | p. 3, p. 6 | Tier 2 expected domain |
| FR-08 | FEA-08 | Allow employers and assigned recruiters to create, publish, and manage job requirements across all in-scope job categories. | Must | Job requirement stores positions, requirements, publish state, consultant openness, and owning company. | STATED | p. 2, p. 3, p. 6 | NOT APPLICABLE |
| FR-09 | FEA-09 | Allow creation of questionnaires attached to job requirements. | Must | Questionnaire links directly to a job requirement record. | STATED | p. 2, p. 6 | NOT APPLICABLE |
| FR-10 | FEA-10 | Support candidate job search and submission of job applications with stored search and application history. | Must | Applications link a candidate to a job requirement and record application timestamp. | STATED | p. 2, p. 3, p. 6 | NOT APPLICABLE |
| FR-11 | FEA-11 | Track each application across pipeline stages: applied, shortlisted, interviewed, offered, joined, and rejected. | Must | Application status transitions are stored using lookup codes rather than free text. | STATED | p. 2, p. 3, p. 6 | NOT APPLICABLE |
| FR-12 | FEA-12 | Support registration, login, credential management, role assignment, and permission enforcement for all nine roles. | Must | Users cannot read or change data outside their role; credentials use unique constraints and sensitive classification. | STATED | p. 2, p. 3, p. 8, p. 10, p. 11 | NOT APPLICABLE |
| FR-13 | FEA-13 | Store user consent records linked to user accounts. | Must | Each consent record is linked to a user and retained in the Administration module. | STATED | p. 3, p. 6, p. 10 | Purpose and withdrawal mechanism NOT STATED; see GAP-09. |
| FR-14 | FEA-14 | Allow blocking of users and companies, preventing blocked employers, recruiters, or consultants from seeing a candidate who blocked them. | Must | Query tests confirm a blocked party cannot retrieve the blocking candidate's profile. | STATED | p. 2, p. 3, p. 6, p. 10 | NOT APPLICABLE |
| FR-15 | FEA-15 | Maintain an append-only audit trail of sensitive actions and a system error log. | Must | Application users cannot update or delete audit trail records. | STATED | p. 2, p. 3, p. 4 (Rule group 4), p. 6, p. 10 | NOT APPLICABLE |
| FR-16 | FEA-16 | Support employer and client organisation registration, location tracking, tax/registration identifiers, and external verification status. | Must | Tax and registration identifiers are stored as text with country and type codes and tagged Sensitive. | STATED | p. 2, p. 3, p. 4, p. 5, p. 6, p. 8 | NOT APPLICABLE |
| FR-17 | FEA-17 | Maintain organisation hierarchies, account administrators, account status, and effective-dated recruiter mappings. | Must | Each recruiter mapping links a recruiter to an organisation with effective dates. | STATED | p. 3, p. 6, p. 8 | NOT APPLICABLE |
| FR-18 | FEA-18 | Maintain separate gig worker profiles with availability, service offerings, charge rates, and gig projects. | Must | Gig worker profiles are distinct from permanent/temporary candidate profiles. | STATED | p. 2, p. 3, p. 6, p. 8 | NOT APPLICABLE |
| FR-19 | FEA-19 | Allow posting gig requests with start/end windows and fixed or rate-based pricing, and one-way worker applications accepted or rejected by the requester. | Must | End date/time is not earlier than start; non-overlapping gig windows are enforced for the same gig worker. | STATED | p. 2, p. 3, p. 4, p. 6, p. 8 | NOT APPLICABLE |
| FR-20 | FEA-20 | Allow gig requesters to maintain favourite and blacklisted gig worker lists. | Must | Favourite and blacklist entries link requester to gig worker profile. | STATED | p. 2, p. 3, p. 6 | NOT APPLICABLE |
| FR-21 | FEA-21 | Store external gig fulfilment handoff references, assignment statuses, and reconciled earnings references (estimated, total, projected). | Must | Fulfilment execution is excluded; only handoff reference, status, and external earnings references are stored. | STATED | p. 2, p. 3, p. 5, p. 6, p. 8 | NOT APPLICABLE |
| FR-22 | FEA-22 | Allow gig requesters to rate completed gigs. | Must | Ratings link to completed gig assignments/requests. | STATED | p. 2, p. 3, p. 6, p. 8 | NOT APPLICABLE |
| FR-23 | FEA-23 | Manage subscription licences with explicit positive-integer limits for max users per licence and max devices per user, plus seat allocation. | Must | Database check constraints reject zero or negative user/device limits. | STATED | p. 3, p. 4 (Rule group 9), p. 6, p. 9 | NOT APPLICABLE |
| FR-24 | FEA-24 | Register user devices, record active sessions and login attempts, and enforce device limits concurrently at login. | Must | Concurrent logins cannot exceed licence device limit; excess attempts are recorded in the audit trail. | STATED | p. 3, p. 4 (Rule group 2, 9), p. 6, p. 9 | NOT APPLICABLE |
| FR-25 | FEA-25 | Allow revoking registered devices and active sessions so revoked sessions stop counting toward the device limit. | Must | Every revocation creates an audit trail entry; expired or revoked sessions are excluded from active count. | STATED | p. 4 (Rule group 9), p. 6, p. 9 | NOT APPLICABLE |
| FR-26 | FEA-26 | Support candidate sourcing by employers/recruiters, bulk outreach batches and recipients, and sourcing shortlists. | Must | Sourcing shortlists reference Jobs and Applications shortlists; bulk outreach tracks batch and recipient records. | STATED | p. 2, p. 6, p. 9 | NOT APPLICABLE |
| FR-27 | FEA-27 | Allow consultants to submit sourcing requests for requirements open to consultants, and allow employers to accept or decline them. | Must | Database/access rule prevents consultants from acting on requirements not open to consultants. | STATED | p. 2, p. 3, p. 6, p. 9 | NOT APPLICABLE |
| FR-28 | FEA-28 | Manage subscription plans, entitlements, renewals, cancellations, and non-overlapping subscription periods per licence. | Must | Constraint or exclusion rule prevents overlapping subscription periods for the same licence. | STATED | p. 3, p. 4 (Rule group 10), p. 6, p. 9 | NOT APPLICABLE |
| FR-29 | FEA-29 | Store payment orders, payment status, invoices, refunds, and external payment gateway references without card or bank data. | Must | Monetary amounts use fixed-precision decimals with companion currency codes; no card or bank data stored. | STATED | p. 3, p. 4 (Rule group 3), p. 5, p. 6, p. 9 | NOT APPLICABLE |
| FR-30 | FEA-30 | Support wallet balance tracking, recharges, and credit consumption for postings, profile downloads, and outreach via an append-only ledger. | Must | Corrections are stored as new ledger entries referencing the original, never as updates. | STATED | p. 2, p. 3, p. 4 (Rule group 10), p. 6, p. 9 | NOT APPLICABLE |
| FR-31 | FEA-31 | Record append-only candidate profile download history with actor, subject, timestamp, and associated credit deduction. | Must | Every profile download creates an immutable history row linked to any credit deduction. | STATED | p. 3, p. 4 (Rule group 10), p. 6, p. 9 | NOT APPLICABLE |
| FR-32 | FEA-32 | Store user notification, job alert, language, and privacy preferences. | Must | Each preference record is linked to a user account. | STATED | p. 3, p. 6, p. 10 | NOT APPLICABLE |
| FR-33 | FEA-33 | Track notification and job alert delivery status across email, SMS, and messaging app providers without storing message bodies longer than required for audit. | Must | Delivery rows record status and provider reference; message bodies are not retained beyond audit need. | STATED | p. 2, p. 5, p. 6, p. 10 | NOT APPLICABLE |
| FR-34 | FEA-34 | Support community posts and reactions. | Should | Reactions link to community posts and actors. | STATED | p. 3, p. 6, p. 10 | Tier 2 expected domain |
| FR-35 | FEA-35 | Support submission and management of support tickets and FAQs. | Should | Support tickets and FAQ entries are stored and retrievable. | CONFLICTING | p. 2, p. 3, p. 6, p. 10 | Priority conflicts between Section 2 Core Workflows (Must) and Section 4 Tier 2 (Should). See GAP-26. |
| FR-36 | FEA-36 | Maintain a star schema of dimensions, facts, and aggregates prefixed to distinguish analytical objects from transactional tables. | Must | Analytical objects follow stated naming prefixes and refresh rules. | STATED | p. 2, p. 4 (Rule group 8), p. 6, p. 10 | KPI definitions in missing Section 8; see GAP-23. |

### 3.2 Roles and actors (F2)

#### Stakeholders (F2.1)

| ID | Stakeholder | Status | Source | Note |
| --- | --- | --- | --- | --- |
| STK-01 | Northbridge Workforce Systems | STATED | p. 1, p. 2 | Platform operator and hackathon sponsor |
| STK-02 | Candidates | STATED | p. 2 | Job seekers and gig workers |
| STK-03 | Employers and client organisations | STATED | p. 2, p. 3 | Organisations posting job/gig requirements |
| STK-04 | Recruiters | STATED | p. 2 | Company-assigned hiring staff |
| STK-05 | Consultants | STATED | p. 2 | Freelance recruiters in consultant marketplace |
| STK-06 | Placement Officers (TPO) | STATED | p. 2 | Campus and fresher hiring contact |
| STK-07 | Platform Administrators | STATED | p. 2 | Super Admin, Admin, and Account Admin |

#### Actors (F2.2, F2.3, F2.6)

| ID | Actor | Actor type | Roles held | Goal | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ACT-01 | Super Admin | Person | ROL-01 | Full platform administration and oversight | STATED | p. 2 | NOT APPLICABLE |
| ACT-02 | Admin | Person | ROL-02 | Platform administration, audit, verification, and support | STATED | p. 2 | NOT APPLICABLE |
| ACT-03 | Account Admin | Person | ROL-03 | Manage organisation account, hierarchy, licences, and seats | STATED | p. 2, p. 3, p. 8 | NOT APPLICABLE |
| ACT-04 | Guest | Person | ROL-04 | Browse public information and FAQs before registration | STATED | p. 2 | NOT APPLICABLE |
| ACT-05 | Candidate | Person | ROL-05 | Build profile/resume, search and apply to jobs/gigs, block unwanted parties | STATED | p. 2 | NOT APPLICABLE |
| ACT-06 | Employer | Person | ROL-06 | Verify organisation, post jobs/gigs, manage applications, wallet, and sourcing | STATED | p. 2 | NOT APPLICABLE |
| ACT-07 | Recruiter | Person | ROL-07 | Source candidates and manage company-assigned job requirements | STATED | p. 2 | NOT APPLICABLE |
| ACT-08 | Consultant | Person | ROL-08 | Request and source candidates for consultant-open job requirements | STATED | p. 2 | NOT APPLICABLE |
| ACT-09 | Placement Officer (TPO) | Person | ROL-09 | Participate in campus and fresher hiring | STATED | p. 2 | Specific detailed permissions NOT STATED |
| ACT-10 | Payment gateway | External system | NOT APPLICABLE | Exchange payment transaction references, status, and amounts | STATED | p. 5 | Boundary decisions pending; see GAP-28. |
| ACT-11 | Identity verification service | External system | NOT APPLICABLE | Return national identity verification outcome and token | STATED | p. 5 | Boundary decisions pending; see GAP-28. |
| ACT-12 | Company registration and tax verification service | External system | NOT APPLICABLE | Verify company registration and tax identifiers | STATED | p. 5 | Boundary decisions pending; see GAP-28. |
| ACT-13 | Gig fulfilment system | External system | NOT APPLICABLE | Fulfil accepted gigs and supply reconciled earnings references | STATED | p. 2, p. 5 | Boundary decisions pending; see GAP-28. |
| ACT-14 | Legacy job and candidate systems | External system | NOT APPLICABLE | Provide legacy migration and periodic sync data | STATED | p. 2, p. 5 | Boundary decisions pending; see GAP-28. |
| ACT-15 | Messaging and notification providers | External system | NOT APPLICABLE | Deliver email, SMS, and messaging app notifications and return delivery status | STATED | p. 5 | Boundary decisions pending; see GAP-28. |
| ACT-16 | Social sharing service | External system | NOT APPLICABLE | Receive outbound share links | STATED | p. 5 | Boundary decisions pending; see GAP-28. |
| ACT-17 | Mapping and geolocation service | External system | NOT APPLICABLE | Supply coordinates and place references (optional) | STATED | p. 5 | Boundary decisions pending; see GAP-28. |
| ACT-18 | Company review and salary data source | External system | NOT APPLICABLE | Supply reference-only company review and salary data with refresh date | STATED | p. 5 | Boundary decisions pending; see GAP-28. |
| ACT-19 | Data retention scheduled process | Scheduled job | NOT APPLICABLE | Execute candidate data retention and deletion on inactivity/request | STATED | p. 4 (Rule group 4) | "in the schema or in a scheduled process" |
| ACT-20 | Analytics aggregate refresh job | Scheduled job | NOT APPLICABLE | Refresh analytical mart aggregates | INFERRED | p. 10 (B58) | B58 requires "aggregate refresh rules", implying a scheduled refresh process. |

#### Roles (F2.4)

| ID | Role | Status | Source | Note |
| --- | --- | --- | --- | --- |
| ROL-01 | Super Admin | STATED | p. 2 | NOT APPLICABLE |
| ROL-02 | Admin | STATED | p. 2 | NOT APPLICABLE |
| ROL-03 | Account Admin | STATED | p. 2 | NOT APPLICABLE |
| ROL-04 | Guest | STATED | p. 2 | NOT APPLICABLE |
| ROL-05 | Candidate | STATED | p. 2 | NOT APPLICABLE |
| ROL-06 | Employer | STATED | p. 2 | Sub-roles inside employer organisation explicitly out of scope (p. 2) |
| ROL-07 | Recruiter | STATED | p. 2 | Company-scoped access only |
| ROL-08 | Consultant | STATED | p. 2 | Consultant-open requirements only |
| ROL-09 | Placement Officer (TPO) | STATED | p. 2 | NOT APPLICABLE |

#### Permissions (F2.5)

| Role | Feature | Permission | Source |
| --- | --- | --- | --- |
| ROL-01 | FEA-01 | View, Create, Edit, Delete | p. 2, p. 6 |
| ROL-01 | FEA-02 | View, Create, Edit, Delete | p. 2, p. 6 |
| ROL-01 | FEA-12 | View, Create, Edit, Approve, Delete | p. 2, p. 3 |
| ROL-01 | FEA-13 | View | p. 2, p. 3 |
| ROL-01 | FEA-14 | View, Create, Delete | p. 2, p. 3 |
| ROL-01 | FEA-15 | View | p. 2, p. 4 (append-only) |
| ROL-01 | FEA-16 | View, Approve | p. 2, p. 3 |
| ROL-01 | FEA-23 | View, Create, Edit | p. 2, p. 3, p. 4 |
| ROL-01 | FEA-25 | View, Approve, Delete | p. 2, p. 4 |
| ROL-01 | FEA-28 | View, Create, Edit | p. 2, p. 3 |
| ROL-01 | FEA-29 | View, Approve | p. 2, p. 3 |
| ROL-01 | FEA-35 | View, Edit | p. 2, p. 3 |
| ROL-01 | FEA-36 | View | p. 2, p. 6 |
| ROL-02 | FEA-01 | View, Create, Edit | p. 2, p. 6 |
| ROL-02 | FEA-02 | View, Create, Edit | p. 2, p. 6 |
| ROL-02 | FEA-12 | View, Edit | p. 2, p. 3 |
| ROL-02 | FEA-15 | View | p. 2, p. 4 |
| ROL-02 | FEA-16 | View, Approve | p. 2, p. 3 |
| ROL-02 | FEA-34 | View, Delete | p. 2, p. 3 |
| ROL-02 | FEA-35 | View, Create, Edit | p. 2, p. 3 |
| ROL-02 | FEA-36 | View | p. 2, p. 6 |
| ROL-03 | FEA-17 | View, Create, Edit | p. 2, p. 3, p. 8 |
| ROL-03 | FEA-23 | View, Create, Edit | p. 2, p. 3, p. 4 |
| ROL-03 | FEA-24 | View | p. 2, p. 4 |
| ROL-03 | FEA-25 | View, Approve | p. 2, p. 4 |
| ROL-03 | FEA-28 | View, Create, Edit | p. 2, p. 3 |
| ROL-03 | FEA-29 | View, Create | p. 2, p. 3 |
| ROL-03 | FEA-30 | View, Create | p. 2, p. 3 |
| ROL-03 | FEA-31 | View | p. 2, p. 3 |
| ROL-04 | FEA-08 | View | p. 2 |
| ROL-04 | FEA-12 | Create | p. 2 |
| ROL-04 | FEA-35 | View | p. 2 |
| ROL-05 | FEA-03 | View, Create, Edit | p. 2, p. 3 |
| ROL-05 | FEA-04 | View, Create, Edit, Delete | p. 2, p. 3 |
| ROL-05 | FEA-05 | View, Create | p. 2, p. 3 |
| ROL-05 | FEA-06 | View, Create | p. 3 |
| ROL-05 | FEA-07 | View | p. 3 |
| ROL-05 | FEA-10 | View, Create | p. 2, p. 3 |
| ROL-05 | FEA-11 | View | p. 2, p. 3 |
| ROL-05 | FEA-12 | View, Edit | p. 2, p. 3 |
| ROL-05 | FEA-13 | View, Create, Edit | p. 3 |
| ROL-05 | FEA-14 | View, Create, Delete | p. 2 |
| ROL-05 | FEA-18 | View, Create, Edit | p. 2, p. 3 |
| ROL-05 | FEA-19 | View, Create | p. 2 |
| ROL-05 | FEA-21 | View | p. 2 |
| ROL-05 | FEA-24 | View, Create | p. 3, p. 4 |
| ROL-05 | FEA-25 | Delete | p. 4 |
| ROL-05 | FEA-32 | View, Edit | p. 2, p. 3 |
| ROL-05 | FEA-33 | View | p. 2 |
| ROL-05 | FEA-34 | View, Create, Edit | p. 3 |
| ROL-05 | FEA-35 | View, Create | p. 2 |
| ROL-06 | FEA-08 | View, Create, Edit | p. 2, p. 3 |
| ROL-06 | FEA-09 | View, Create, Edit | p. 2 |
| ROL-06 | FEA-11 | View, Edit, Approve | p. 2, p. 3 |
| ROL-06 | FEA-14 | View, Create, Delete | p. 2 |
| ROL-06 | FEA-16 | View, Create, Edit | p. 2, p. 3 |
| ROL-06 | FEA-17 | View, Edit | p. 3 |
| ROL-06 | FEA-19 | View, Create, Edit, Approve | p. 2 |
| ROL-06 | FEA-20 | View, Create, Delete | p. 2 |
| ROL-06 | FEA-21 | View | p. 2, p. 5 |
| ROL-06 | FEA-22 | Create | p. 2 |
| ROL-06 | FEA-26 | View, Create | p. 2 |
| ROL-06 | FEA-27 | View, Approve | p. 2 |
| ROL-06 | FEA-29 | View, Create | p. 2, p. 3 |
| ROL-06 | FEA-30 | View, Create | p. 2, p. 3 |
| ROL-06 | FEA-31 | View, Create | p. 3 |
| ROL-06 | FEA-32 | View, Edit | p. 3 |
| ROL-06 | FEA-33 | View | p. 2 |
| ROL-06 | FEA-35 | View, Create | p. 2 |
| ROL-06 | FEA-36 | View | p. 2 |
| ROL-07 | FEA-06 | View, Create | p. 3 |
| ROL-07 | FEA-08 | View, Edit | p. 2 (company-assigned only) |
| ROL-07 | FEA-11 | View, Edit | p. 2, p. 3 |
| ROL-07 | FEA-26 | View, Create | p. 2 |
| ROL-07 | FEA-31 | View, Create | p. 3 |
| ROL-07 | FEA-33 | View | p. 2 |
| ROL-08 | FEA-08 | View | p. 2 (consultant-open only) |
| ROL-08 | FEA-26 | View, Create | p. 2 |
| ROL-08 | FEA-27 | View, Create | p. 2 |
| ROL-08 | FEA-31 | View, Create | p. 3 |
| ROL-09 | FEA-08 | View | p. 2 (campus/fresher context) |
| ROL-09 | FEA-10 | View | p. 2 (INFERRED from campus/fresher role) |

### 3.3 Workflows (F3)

#### Workflows (F3.1, F3.2, F3.6)

| ID | Workflow | Trigger | End state | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01 | Candidate onboarding and profile building | Guest registers as candidate | Candidate profile, resume, and self-assessment saved | STATED | p. 2 | NOT APPLICABLE |
| WF-02 | Job search, application, and status tracking | Candidate searches published jobs | Application progresses through pipeline to joined or rejected | STATED | p. 2, p. 3 | NOT APPLICABLE |
| WF-03 | Employer registration, verification, and job posting | Employer registers organisation | Verified organisation posts job requirement | STATED | p. 2, p. 5 | NOT APPLICABLE |
| WF-04 | Job questionnaire creation | Employer creates or edits job requirement | Questionnaire attached to job requirement | STATED | p. 2 | NOT APPLICABLE |
| WF-05 | Candidate sourcing and bulk outreach | Employer or recruiter initiates sourcing | Outreach batch sent and shortlist updated | STATED | p. 2, p. 9 | NOT APPLICABLE |
| WF-06 | Consultant sourcing request approval | Consultant requests to source for an open job | Employer accepts or declines request | STATED | p. 2 | NOT APPLICABLE |
| WF-07 | Blocking of users and companies | Candidate or user initiates a block | Blocked party cannot view the blocking candidate | STATED | p. 2 | NOT APPLICABLE |
| WF-08 | Wallet recharge and credit consumption | Employer or Account Admin recharges wallet or performs paid action | Ledger entry appended and wallet balance updated | STATED | p. 2, p. 4 | NOT APPLICABLE |
| WF-09 | Notifications and job alerts delivery | Platform event or alert schedule triggers notification | Delivery status recorded from provider | STATED | p. 2, p. 5 | NOT APPLICABLE |
| WF-10 | Support ticket submission and FAQ lookup | User seeks help or reports issue | FAQ viewed or support ticket recorded | STATED | p. 2 | NOT APPLICABLE |
| WF-11 | Gig request, application, external fulfilment, and rating | Employer posts gig request | Completed gig reconciled and rated | STATED | p. 2, p. 5 | NOT APPLICABLE |

#### Steps (F3.3, F3.4, F3.5)

| Step | Action | Actor | Feature | Decision | Exception | Source |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01.1 | Register account and log in | ACT-04 | FEA-12 | Device limit met? Yes: deny and audit. No: create session. | NOT STATED | p. 2, p. 4 |
| WF-01.2 | Record consent and preferences | ACT-05 | FEA-13 | NOT APPLICABLE | NOT STATED | p. 3 |
| WF-01.3 | Build candidate profile and projects | ACT-05 | FEA-03 | NOT APPLICABLE | NOT STATED | p. 2, p. 3 |
| WF-01.4 | Create resume version and complete self-assessment | ACT-05 | FEA-04 | NOT APPLICABLE | NOT STATED | p. 2 |
| WF-02.1 | Search published job requirements | ACT-05 | FEA-10 | NOT APPLICABLE | NOT STATED | p. 2 |
| WF-02.2 | Submit application | ACT-05 | FEA-10 | NOT APPLICABLE | NOT STATED | p. 2 |
| WF-02.3 | Move application through applied, shortlisted, interviewed, offered, joined, or rejected | ACT-06 | FEA-11 | Offer accepted? Yes: joined. No: rejected. | NOT STATED | p. 2, p. 3 |
| WF-03.1 | Register employer organisation with tax/registration IDs | ACT-06 | FEA-16 | NOT APPLICABLE | NOT STATED | p. 2, p. 3 |
| WF-03.2 | Verify organisation externally | ACT-12 | FEA-16 | Verified? Yes: enable posting. No: hold pending/rejected. | NOT STATED | p. 2, p. 5 |
| WF-03.3 | Post job requirement | ACT-06 | FEA-08 | NOT APPLICABLE | NOT STATED | p. 2 |
| WF-04.1 | Create questionnaire and attach to job requirement | ACT-06 | FEA-09 | NOT APPLICABLE | NOT STATED | p. 2 |
| WF-05.1 | Search candidate profiles respecting blocks | ACT-07 | FEA-26 | Blocked? Yes: exclude candidate. No: include. | NOT STATED | p. 2 |
| WF-05.2 | Download profile and deduct wallet credit | ACT-07 | FEA-31 | Sufficient credits? Yes: record download and ledger entry. No: block action. | NOT STATED | p. 2, p. 3, p. 4 |
| WF-05.3 | Send bulk outreach batch and shortlist candidates | ACT-07 | FEA-26 | NOT APPLICABLE | NOT STATED | p. 2, p. 9 |
| WF-06.1 | Submit sourcing request for consultant-open job | ACT-08 | FEA-27 | Open to consultants? Yes: allow request. No: deny. | NOT STATED | p. 2, p. 9 |
| WF-06.2 | Accept or decline consultant request | ACT-06 | FEA-27 | Accept or decline recorded. | NOT STATED | p. 2 |
| WF-07.1 | Add employer, recruiter, or consultant to block list | ACT-05 | FEA-14 | NOT APPLICABLE | NOT STATED | p. 2 |
| WF-07.2 | Hide candidate from blocked party in subsequent queries | ACT-05 | FEA-14 | NOT APPLICABLE | NOT STATED | p. 2 |
| WF-08.1 | Recharge wallet through payment gateway | ACT-06 | FEA-29 | Payment succeeded? Yes: append wallet credit entry. No: record failed status. | NOT STATED | p. 2, p. 5 |
| WF-08.2 | Consume credits for posting, profile download, or outreach | ACT-06 | FEA-30 | NOT APPLICABLE | NOT STATED | p. 2, p. 4 |
| WF-09.1 | Dispatch notification via external messaging provider | ACT-15 | FEA-33 | NOT APPLICABLE | NOT STATED | p. 2, p. 5 |
| WF-09.2 | Record delivery status | ACT-15 | FEA-33 | NOT APPLICABLE | NOT STATED | p. 5 |
| WF-10.1 | Browse FAQs or submit support ticket | ACT-05 | FEA-35 | Resolved by FAQ? Yes: end. No: create ticket. | NOT STATED | p. 2 |
| WF-11.1 | Post gig request with window and price | ACT-06 | FEA-19 | NOT APPLICABLE | NOT STATED | p. 2 |
| WF-11.2 | Apply to gig request (one-way) | ACT-05 | FEA-19 | Overlapping window? Yes: reject. No: accept application. | NOT STATED | p. 2, p. 8 |
| WF-11.3 | Accept or reject gig application | ACT-06 | FEA-19 | Accepted? Yes: hand off to external fulfilment. No: close application. | NOT STATED | p. 2 |
| WF-11.4 | Reconcile external fulfilment status and earnings | ACT-13 | FEA-21 | NOT APPLICABLE | NOT STATED | p. 2, p. 5 |
| WF-11.5 | Rate completed gig | ACT-06 | FEA-22 | NOT APPLICABLE | NOT STATED | p. 2 |

### 3.4 Business requirements and rules (F4)

#### Business requirements (F4.1, F4.2)

| ID | Business requirement | Success measure | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| BRQ-01 | Consolidate job requirements, candidate profiles, and applications from fragmented legacy systems into one consistent schema | NOT STATED | STATED | p. 2 | See GAP-22 |
| BRQ-02 | Provide a single unified view of the hiring pipeline | NOT STATED | STATED | p. 2 | See GAP-22 |
| BRQ-03 | Improve candidate retention on platform channels | NOT STATED | STATED | p. 2 | See GAP-22 |
| BRQ-04 | Support transactional workflows and analytics at full scale | 10 million candidate profiles, 1 million job requirements, and 100 million applications | STATED | p. 2, p. 5 | Extrapolated from laptop-scale seed |
| BRQ-05 | Support gig and project-based work as the primary revenue category | NOT STATED | STATED | p. 2 | See GAP-22 |
| BRQ-06 | Match or exceed candidate and employer profile data coverage of Naukri, Monster, and LinkedIn | Coverage comparison against at least 3 competitor job platforms | STATED | p. 3 | NOT APPLICABLE |

#### Business rules (F4.3 to F4.6)

| ID | Business rule | Condition | Outcome | Rule exception | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BR-01 | Privilege enforcement layer | Any privileged action | Enforce in database or access layer, not only in the UI | NOT APPLICABLE | STATED | p. 2 | NOT APPLICABLE |
| BR-02 | Recruiter company-scoped access | Recruiter accesses job requirements | May see and act only on requirements assigned to their own company | NOT APPLICABLE | STATED | p. 2 | NOT APPLICABLE |
| BR-03 | Consultant openness restriction | Consultant accesses or requests to source a job requirement | Permitted only when requirement is open to consultants | NOT APPLICABLE | STATED | p. 2, p. 9 (B46) | NOT APPLICABLE |
| BR-04 | Candidate blocking visibility rule | Candidate blocks an employer, recruiter, or consultant | Blocked party must not see that candidate | NOT APPLICABLE | STATED | p. 2, p. 10 (B59) | NOT APPLICABLE |
| BR-05 | No recruiter-registered candidates | Recruiter interacts with candidate | Recruiter cannot register candidates on a candidate's behalf; may only contact them | NOT APPLICABLE | STATED | p. 2 | NOT APPLICABLE |
| BR-06 | Append-only audit trail | Any sensitive action occurs | Record event in append-only audit trail; app users cannot update or delete | NOT APPLICABLE | STATED | p. 2, p. 4 (Rule group 4) | NOT APPLICABLE |
| BR-07 | Gig request window and pricing | Gig request is created | Must carry start/end window and fixed or rate-based price | NOT APPLICABLE | STATED | p. 2 | NOT APPLICABLE |
| BR-08 | One-way gig bidding | Gig application submitted | Gig workers apply; bids do not flow in both directions; requester accepts or rejects | NOT APPLICABLE | STATED | p. 2 | NOT APPLICABLE |
| BR-09 | Separate gig worker profile | Worker participates in gig marketplace | Must hold separate profile from permanent/temporary candidates | NOT APPLICABLE | STATED | p. 2 | NOT APPLICABLE |
| BR-10 | External gig fulfilment boundary | Gig application is accepted | Fulfilment runs externally; platform stores handoff reference, status, and reconciled earnings only | NOT APPLICABLE | STATED | p. 2, p. 5 | NOT APPLICABLE |
| BR-11 | Non-overlapping gig windows | Gig assignments created for same gig worker | Gig windows cannot overlap for the same gig worker | NOT APPLICABLE | STATED | p. 8 (B35) | NOT APPLICABLE |
| BR-12 | Positive licence limits | Licence is created or updated | Max users per licence and max devices per user must be positive integers via check constraint | NOT APPLICABLE | STATED | p. 4 (Rule group 9) | NOT APPLICABLE |
| BR-13 | Concurrent device limit enforcement | User logs in | Active sessions cannot exceed licence device limit; excess attempt is audited | Expired or revoked sessions do not count (BR-14) | STATED | p. 4 (Rule group 2, 9), p. 9 (B45) | NOT APPLICABLE |
| BR-14 | Expired/revoked session exclusion | Counting active sessions against device limit | Expired or revoked sessions are excluded from count | NOT APPLICABLE | STATED | p. 4 (Rule group 9) | NOT APPLICABLE |
| BR-15 | Append-only payment and wallet ledgers | Payment or wallet ledger adjustment | Corrections recorded as new entries referencing the original, never as updates | NOT APPLICABLE | STATED | p. 4 (Rule group 10) | NOT APPLICABLE |
| BR-16 | Non-overlapping subscription periods | Subscription periods stored for same licence | Periods must not overlap for the same licence | NOT APPLICABLE | STATED | p. 4 (Rule group 10), p. 9 (B47) | NOT APPLICABLE |
| BR-17 | Append-only download and view history | Profile downloaded or viewed | Record actor, subject, timestamp, and credit deduction (where applicable); immutable | NOT APPLICABLE | STATED | p. 4 (Rule group 10) | NOT APPLICABLE |
| BR-18 | Valid date ranges and salary bounds | Date range or min/max salary stored | End date not earlier than start; min salary not greater than max | NOT APPLICABLE | STATED | p. 4 (Rule group 2, 3) | NOT APPLICABLE |
| BR-19 | Soft-delete exclusion | Soft-deleted entity queried | Record carries deleted_at and is excluded from default queries | Hard-deleted entities | STATED | p. 4 (Rule group 4) | NOT APPLICABLE |
| BR-20 | Monetary precision and currency | Money value stored | Fixed-precision decimal (never float) with companion currency code column | NOT APPLICABLE | STATED | p. 4 (Rule group 3) | NOT APPLICABLE |
| BR-21 | Unknown vs. not applicable values | Missing or unknown value stored | Sentinel values (zero, "NA", empty string) must not be used for missing | NOT APPLICABLE | STATED | p. 4 (Rule group 5) | NOT APPLICABLE |

### 3.5 Data entities (F5)

#### Entities (F5.1, F5.2, F5.4, F5.5, F5.6)

| ID | Entity | Key attributes | Stages | Data source | Sensitivity | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ENT-01 | User account | id, email, phone, status, credentials | NOT STATED | User entry | Sensitive | STATED | p. 3, p. 4, p. 6, p. 10 | Credentials tagged Sensitive |
| ENT-02 | Role and permission | id, role_name, permission_code | NOT APPLICABLE | User entry | Internal | STATED | p. 2, p. 3, p. 6, p. 8 | NOT APPLICABLE |
| ENT-03 | Consent record | id, user_id, consent_status, recorded_at | NOT STATED | User entry | Personal | STATED | p. 3, p. 6, p. 10 | NOT APPLICABLE |
| ENT-04 | Blocking entry | id, blocker_id, blocked_party_id, reason | NOT APPLICABLE | User entry | Internal | STATED | p. 2, p. 3, p. 6, p. 10 | NOT APPLICABLE |
| ENT-05 | Audit trail entry | id, actor_id, action, target_id, created_at | NOT APPLICABLE | Calculated | Internal | STATED | p. 2, p. 3, p. 4, p. 6 | Append-only |
| ENT-06 | System error log | id, error_code, detail, created_at | NOT APPLICABLE | Calculated | Internal | STATED | p. 3 | NOT APPLICABLE |
| ENT-07 | Reference master lookup | id, code, display_name, active_flag, sort_order | NOT APPLICABLE | User entry | Public | STATED | p. 3, p. 4, p. 6 | Cities, states, countries, skills, qualifications, industries, job roles, employment/work types, languages |
| ENT-08 | UI translation key | id, label_key, language_code, translated_text | NOT APPLICABLE | User entry | Public | STATED | p. 4, p. 6 | NOT APPLICABLE |
| ENT-09 | Candidate profile | id, user_id, name, contact, education, experience, skills, languages, completion_score | NOT STATED | User entry | Personal | STATED | p. 2, p. 3, p. 6 | National IDs/contact require PII handling |
| ENT-10 | Resume version and template | id, candidate_id, template_id, version, body, language | NOT STATED | User entry | Personal | STATED | p. 2, p. 3, p. 6 | Tier 2 expected domain |
| ENT-11 | Profile project | id, profile_id, role, duration, outcome | NOT APPLICABLE | User entry | Personal | STATED | p. 3 | Candidate and gig projects |
| ENT-12 | Assessment and score | id, candidate_id, assessment_id, score | NOT STATED | User entry | Personal | STATED | p. 2, p. 3, p. 6 | Tier 2 expected domain |
| ENT-13 | Course enrolment | id, candidate_id, course_id, status | NOT STATED | User entry | Personal | STATED | p. 3, p. 6 | Tier 2 expected domain |
| ENT-14 | Profile view history | id, viewer_id, candidate_id, viewed_at | NOT APPLICABLE | Calculated | Internal | STATED | p. 3, p. 4, p. 6 | Append-only |
| ENT-15 | Candidate activity log | id, candidate_id, event_type, occurred_at | NOT APPLICABLE | Calculated | Personal | STATED | p. 3, p. 6 | Login, profile update, resume download |
| ENT-16 | Shortlist and bookmark | id, actor_id, candidate_id, job_requirement_id | NOT APPLICABLE | User entry | Internal | STATED | p. 3, p. 6 | NOT APPLICABLE |
| ENT-17 | Employer / client organisation | id, legal_name, locations, tax_reg_id, country_code, verification_status, account_status | NOT STATED | User entry | Sensitive | STATED | p. 2, p. 3, p. 4, p. 5, p. 6, p. 8 | Tax/registration IDs tagged Sensitive |
| ENT-18 | Organisation hierarchy and recruiter mapping | id, organisation_id, parent_org_id, account_admin_id, recruiter_id, effective_from, effective_to | NOT APPLICABLE | User entry | Internal | STATED | p. 3, p. 6, p. 8 | Effective-dated recruiter mapping |
| ENT-19 | Job requirement | id, organisation_id, title, positions, requirements, publish_state, consultant_open, job_category | NOT STATED | User entry | Public | STATED | p. 2, p. 3, p. 6 | NOT APPLICABLE |
| ENT-20 | Questionnaire | id, job_requirement_id, questions | NOT APPLICABLE | User entry | Public | STATED | p. 2, p. 6 | NOT APPLICABLE |
| ENT-21 | Job application | id, job_requirement_id, candidate_id, status, applied_at | Applied, Shortlisted, Interviewed, Offered, Joined, Rejected | User entry | Personal | STATED | p. 2, p. 3, p. 6 | Full-scale target: 100M rows |
| ENT-22 | Gig worker profile | id, user_id, availability, service_offerings, charge_rate, currency_code | NOT STATED | User entry | Personal | STATED | p. 2, p. 3, p. 6, p. 8 | Separate from permanent/temporary candidate profile |
| ENT-23 | Gig request | id, organisation_id, start_at, end_at, pricing_type, price, currency_code | NOT STATED | User entry | Public | STATED | p. 2, p. 3, p. 6, p. 8 | NOT APPLICABLE |
| ENT-24 | Gig application | id, gig_request_id, gig_worker_id, status | Applied, Accepted, Rejected | User entry | Personal | STATED | p. 2, p. 3, p. 6, p. 8 | One-way bidding |
| ENT-25 | Gig assignment and handoff | id, gig_application_id, handoff_ref, assignment_status, estimated_earnings, total_earnings, projected_earnings | NOT STATED | External system | Sensitive | STATED | p. 2, p. 3, p. 5, p. 6, p. 8 | Earnings sourced from external fulfilment system |
| ENT-26 | Gig rating | id, gig_assignment_id, requester_id, rating_value | NOT APPLICABLE | User entry | Public | STATED | p. 2, p. 3, p. 6, p. 8 | NOT APPLICABLE |
| ENT-27 | Gig worker list / blacklist | id, requester_id, gig_worker_id, list_type | NOT APPLICABLE | User entry | Internal | STATED | p. 2, p. 3, p. 6 | Favourite or blacklisted |
| ENT-28 | Subscription licence and seat | id, organisation_id, max_users, max_devices_per_user, seat_allocation | NOT APPLICABLE | User entry | Internal | STATED | p. 3, p. 4, p. 6, p. 9 | Positive integer check constraints |
| ENT-29 | Registered device | id, user_id, device_identifier, status | NOT STATED | User entry | Internal | STATED | p. 3, p. 4, p. 6, p. 9 | NOT APPLICABLE |
| ENT-30 | Active session and login history | id, user_id, device_id, started_at, last_activity_at, ended_at, revoked_at | Active, Expired, Revoked | Calculated | Sensitive | STATED | p. 3, p. 4, p. 6, p. 9 | NOT APPLICABLE |
| ENT-31 | Sourcing request | id, job_requirement_id, consultant_id, decision_status | Requested, Accepted, Declined | User entry | Internal | STATED | p. 2, p. 3, p. 6, p. 9 | NOT APPLICABLE |
| ENT-32 | Bulk outreach batch and recipient | id, actor_id, batch_id, recipient_candidate_id, sent_at | NOT STATED | User entry | Internal | STATED | p. 2, p. 6, p. 9 | NOT APPLICABLE |
| ENT-33 | Subscription plan and period | id, licence_id, plan_id, start_date, end_date, status, entitlements | NOT STATED | User entry | Internal | STATED | p. 3, p. 4, p. 6, p. 9 | Non-overlapping periods per licence |
| ENT-34 | Payment order, invoice, and refund | id, subscription_id, amount, currency_code, status, gateway_ref, invoice_ref | NOT STATED | External system | Sensitive | STATED | p. 3, p. 5, p. 6, p. 9 | No card or bank data stored |
| ENT-35 | Wallet and ledger entry | id, organisation_id, balance, amount, currency_code, entry_type, ref_entry_id | NOT APPLICABLE | Calculated | Sensitive | STATED | p. 2, p. 3, p. 4, p. 6, p. 9 | Append-only ledger |
| ENT-36 | Profile download history | id, actor_id, candidate_id, downloaded_at, credit_deduction | NOT APPLICABLE | Calculated | Internal | STATED | p. 3, p. 4, p. 6, p. 9 | Append-only |
| ENT-37 | User preferences | id, user_id, notification_prefs, job_alert_prefs, language_code, privacy_settings | NOT APPLICABLE | User entry | Personal | STATED | p. 3, p. 6, p. 10 | NOT APPLICABLE |
| ENT-38 | Notification delivery | id, user_id, channel, delivery_status, provider_ref, sent_at | NOT STATED | External system | Personal | STATED | p. 2, p. 5, p. 6, p. 10 | High-volume write path |
| ENT-39 | Community post and reaction | id, author_id, body, reaction_type | NOT APPLICABLE | User entry | Public | STATED | p. 3, p. 6, p. 10 | Tier 2 expected domain |
| ENT-40 | Support ticket | id, user_id, subject, status | NOT STATED | User entry | Personal | STATED | p. 2, p. 3, p. 6, p. 10 | Tier 2 expected domain |
| ENT-41 | FAQ | id, question, answer, language_code | NOT APPLICABLE | User entry | Public | STATED | p. 2, p. 3, p. 6, p. 10 | Tier 2 expected domain |
| ENT-42 | Referral event | id, referrer_id, referred_user_id, event_date | NOT APPLICABLE | User entry | Internal | STATED | p. 3, p. 6, p. 10 | Tier 2 expected domain |
| ENT-43 | Analytics mart | dimensions, facts, aggregates | NOT APPLICABLE | Calculated | Internal | STATED | p. 2, p. 4, p. 6, p. 10 | Star schema |

#### Relationships (F5.3)

| From | Relationship | To | Source |
| --- | --- | --- | --- |
| ENT-01 | Many to many | ENT-02 | p. 8 (B27) |
| ENT-01 | One to many | ENT-03 | p. 10 (B53) |
| ENT-01 | One to many | ENT-04 | p. 10 (B53) |
| ENT-01 | One to many | ENT-05 | p. 10 (B53) |
| ENT-01 | One to one | ENT-09 | p. 3, p. 6 |
| ENT-01 | One to one | ENT-22 | p. 2, p. 3 |
| ENT-01 | One to many | ENT-29 | p. 9 (B39) |
| ENT-01 | One to many | ENT-30 | p. 10 (B53) |
| ENT-01 | One to one | ENT-37 | p. 10 (B51) |
| ENT-01 | One to many | ENT-38 | p. 10 (B51) |
| ENT-09 | One to many | ENT-10 | p. 3, p. 6 |
| ENT-09 | One to many | ENT-11 | p. 3 |
| ENT-09 | One to many | ENT-12 | p. 3 |
| ENT-09 | One to many | ENT-13 | p. 3 |
| ENT-09 | One to many | ENT-14 | p. 3 |
| ENT-09 | One to many | ENT-15 | p. 3 |
| ENT-17 | One to many | ENT-18 | p. 8 (B28) |
| ENT-17 | One to many | ENT-19 | p. 2, p. 3 |
| ENT-17 | One to many | ENT-23 | p. 2, p. 3 |
| ENT-17 | One to many | ENT-28 | p. 3, p. 9 |
| ENT-17 | One to one | ENT-35 | p. 3, p. 9 |
| ENT-19 | One to many | ENT-20 | p. 2 |
| ENT-19 | One to many | ENT-21 | p. 2, p. 3 |
| ENT-09 | One to many | ENT-21 | p. 2, p. 3 |
| ENT-19 | One to many | ENT-16 | p. 3, p. 6 |
| ENT-19 | One to many | ENT-31 | p. 9 (B40) |
| ENT-23 | One to many | ENT-24 | p. 2, p. 8 |
| ENT-22 | One to many | ENT-24 | p. 2, p. 8 |
| ENT-24 | One to one | ENT-25 | p. 2, p. 8 (B29) |
| ENT-25 | One to one | ENT-26 | p. 2, p. 8 (B29) |
| ENT-22 | Many to many | ENT-27 | p. 2, p. 3 |
| ENT-28 | Many to many | ENT-01 | p. 9 (B39) |
| ENT-29 | One to many | ENT-30 | p. 9 (B39) |
| ENT-28 | One to many | ENT-33 | p. 9 (B41) |
| ENT-33 | One to many | ENT-34 | p. 9 (B41) |
| ENT-35 | One to many | ENT-36 | p. 3, p. 4, p. 9 |
| ENT-32 | Many to many | ENT-09 | p. 9 (B40) |
| ENT-07 | One to many | ENT-08 | p. 4, p. 6 |
| ENT-39 | One to many | ENT-39 | p. 10 (B51) |
| ENT-01 | One to many | ENT-40 | p. 2, p. 10 |
| ENT-01 | One to many | ENT-42 | p. 3, p. 10 |
| ENT-21 | Many to one | ENT-43 | p. 10 (B52) |

## 4. Non-functional requirements

### 4.1 Scalability (N1)

| ID | Sub-parameter | Target and unit | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SCA-01 | N1.1 Total users | 10 million candidate profiles (full-scale target); 1 million candidate profiles (laptop-scale seed). Non-candidate user count NOT STATED. | Whole system | STATED | p. 2, p. 5, p. 11 | See GAP-03 for non-candidate users. |
| NFR-SCA-02 | N1.2 Peak users | NOT STATED | Whole system | NOT STATED | p. 1–12 | See GAP-04. |
| NFR-SCA-03 | N1.3 Data volume | Full-scale target: 10 million candidate profiles, 1 million job requirements, 100 million applications. Laptop-scale seed: 1 million candidate profiles, 100,000 job requirements, 5 million applications. | Whole system | STATED | p. 2, p. 5, p. 11 | NOT APPLICABLE |
| NFR-SCA-04 | N1.4 Growth | NOT STATED | Whole system | NOT STATED | p. 1–12 | See GAP-05. |
| NFR-SCA-05 | N1.5 Response time | NOT STATED | Whole system | NOT STATED | p. 11 (B70) | B70 measures p50, p95, p99 latency, but no numeric target is stated. See GAP-06. |
| NFR-SCA-06 | N1.6 Availability | NOT STATED | Whole system | NOT STATED | p. 1–12 | See GAP-07. |

### 4.2 Compliance (N2)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-CMP-01 | N2.1 Law or standard | NOT STATED | Whole system | NOT STATED | p. 1–12 | See GAP-08. |
| NFR-CMP-02 | N2.2 Obligation | Sensitive data (national identifiers, tax identifiers, bank or payment references, credentials) requires encryption, tokenisation, or masking; raw identity numbers must not be stored in clear text; card or bank data must not be stored. | Whole system | STATED | p. 4 (Rule group 6), p. 5, p. 11 (B75–B77) | NOT APPLICABLE |
| NFR-CMP-03 | N2.3 Consent | Consent records must be stored per user; purpose and withdrawal mechanism NOT STATED. | MOD-04 | STATED | p. 3, p. 6, p. 10 | See GAP-09. |
| NFR-CMP-04 | N2.4 Data retention | Retention rules for candidate data (including deletion on request and on inactivity) must be stated per entity and implemented in schema or scheduled process; months/years duration NOT STATED. | MOD-02 | STATED | p. 4 (Rule group 4) | See GAP-10. |
| NFR-CMP-05 | N2.5 Data location | NOT STATED | Whole system | NOT STATED | p. 1–12 | See GAP-11. |
| NFR-CMP-06 | N2.6 Audit evidence | Append-only audit trail of sensitive actions, rule compliance table, seed validation report, access and audit test results, and backup/restore log. | Whole system | STATED | p. 2, p. 4, p. 11 (B66, B79, B80) | NOT APPLICABLE |

### 4.3 Security (N3)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SEC-01 | N3.1 Sign-in | Password | Whole system | STATED | p. 11 (B78) | Password hashing referenced; SSO/OTP/MFA not stated. |
| NFR-SEC-02 | N3.2 Access control | By role | Whole system | STATED | p. 2, p. 8 (B33), p. 11 (B78, B79) | Enforced in DB or access layer, not only UI. |
| NFR-SEC-03 | N3.3 Encryption | At rest | Whole system | INFERRED | p. 4 (Rule group 6), p. 11 (B75–B77) | PII handling notes require encryption, tokenisation, or masking for stored sensitive data. Encryption in transit NOT STATED; see GAP-12. |
| NFR-SEC-04 | N3.4 Audit log | Every sensitive action, login attempts, attempts to exceed device limit, revoking a device or session, external integration exchanges, and system errors. | Whole system | STATED | p. 2, p. 3, p. 4 (Rule group 4, 9), p. 5, p. 9 (B36) | NOT APPLICABLE |
| NFR-SEC-05 | N3.5 Threat protection | Threat model covering role-based access control, audit trail, password hashing, and session controls; access and audit rule tests. Specific attacks to block NOT STATED. | Whole system | STATED | p. 11 (B78, B79) | See GAP-13. |
| NFR-SEC-06 | N3.6 Backup and recovery | NOT STATED | Whole system | NOT STATED | p. 11 (B80) | Backup/restore test required, but RPO is not stated and Section 10 RTO is missing. See GAP-14. |

### 4.4 User experience (N4)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-UX-01 | N4.1 Devices | NOT STATED | Whole system | NOT STATED | p. 1–12 | Devices mentioned are licensing/session tracking devices, not UI form factors. See GAP-15. |
| NFR-UX-02 | N4.2 Accessibility | NOT STATED | Whole system | NOT STATED | p. 1–12 | See GAP-16. |
| NFR-UX-03 | N4.3 Languages | Multilingual UI data support in UTF-8 end to end with translation table and default-language fallback; specific language list NOT STATED. | MOD-01 | STATED | p. 2, p. 4 (Rule group 3, 7) | See GAP-17. |
| NFR-UX-04 | N4.4 Ease of use | NOT STATED | Whole system | NOT STATED | p. 1–12 | See GAP-18. |
| NFR-UX-05 | N4.5 Notifications | Job alerts and notifications via email, SMS, and messaging app. | MOD-10 | STATED | p. 2, p. 5 | NOT APPLICABLE |
| NFR-UX-06 | N4.6 Error help | NOT STATED | Whole system | NOT STATED | p. 1–12 | UI is out of scope (p. 2). See GAP-19. |

### 4.5 Multi-tenancy (N5)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-MT-01 | N5.1 Tenancy needed | Yes | Whole system | INFERRED | p. 2, p. 3, p. 6, p. 8 | Inferred from separate employer/client accounts, account administrators, organisation hierarchies, licences, seats, and company-scoped recruiter access. |
| NFR-MT-02 | N5.2 Tenant | Employer or client organisation account | Whole system | INFERRED | p. 3, p. 6, p. 8 | Inferred from account profiles, hierarchies, and company-scoped data access. |
| NFR-MT-03 | N5.3 Data separation | Shared tables | Whole system | INFERRED | p. 2, p. 3, p. 6 | Inferred from single relational schema enforcing company-scoped access via recruiter mapping and access control. |
| NFR-MT-04 | N5.4 Tenant settings | NOT STATED | Whole system | NOT STATED | p. 1–12 | See GAP-20. |
| NFR-MT-05 | N5.5 Tenant administrator | Account Admin manages account profile, hierarchy, and organisation administration. | MOD-05 | STATED | p. 2, p. 3, p. 6, p. 8 | NOT APPLICABLE |
| NFR-MT-06 | N5.6 Tenant limits | Maximum users per licence and maximum devices per user; numeric values NOT STATED. | MOD-07 | STATED | p. 3, p. 4 (Rule group 9) | See GAP-21. |

## 5. Links

#### Features to business requirements, business rules, and entities

| Feature | Business requirement it meets | Business rules that control it | Entities it uses |
| --- | --- | --- | --- |
| FEA-01 | BRQ-01 | BR-21 | ENT-07 |
| FEA-02 | NONE | NONE | ENT-08 |
| FEA-03 | BRQ-01, BRQ-03, BRQ-06 | BR-19, BR-21 | ENT-09, ENT-11 |
| FEA-04 | BRQ-03, BRQ-06 | BR-19 | ENT-10 |
| FEA-05 | BRQ-03 | NONE | ENT-12 |
| FEA-06 | BRQ-03, BRQ-06 | BR-17 | ENT-13, ENT-14, ENT-15, ENT-16, ENT-42 |
| FEA-07 | BRQ-03 | NONE | ENT-09 |
| FEA-08 | BRQ-01, BRQ-02, BRQ-04 | BR-02, BR-03, BR-18, BR-19 | ENT-19 |
| FEA-09 | BRQ-01 | NONE | ENT-20 |
| FEA-10 | BRQ-01, BRQ-02, BRQ-04 | BR-04 | ENT-19, ENT-21 |
| FEA-11 | BRQ-02, BRQ-04 | BR-02, BR-06 | ENT-21 |
| FEA-12 | BRQ-01 | BR-01, BR-05, BR-06 | ENT-01, ENT-02, ENT-30 |
| FEA-13 | NONE | BR-06 | ENT-03 |
| FEA-14 | NONE | BR-04 | ENT-04 |
| FEA-15 | NONE | BR-06 | ENT-05, ENT-06 |
| FEA-16 | BRQ-01, BRQ-06 | BR-06, BR-21 | ENT-17 |
| FEA-17 | BRQ-01 | BR-02, BR-18 | ENT-18 |
| FEA-18 | BRQ-05 | BR-09, BR-20 | ENT-22, ENT-11 |
| FEA-19 | BRQ-05 | BR-07, BR-08, BR-11, BR-18, BR-20 | ENT-23, ENT-24 |
| FEA-20 | BRQ-05 | NONE | ENT-27 |
| FEA-21 | BRQ-05 | BR-10, BR-20 | ENT-25 |
| FEA-22 | BRQ-05 | NONE | ENT-26 |
| FEA-23 | NONE | BR-12 | ENT-28 |
| FEA-24 | NONE | BR-13, BR-14 | ENT-29, ENT-30 |
| FEA-25 | NONE | BR-06, BR-14 | ENT-29, ENT-30 |
| FEA-26 | BRQ-02 | BR-04, BR-05 | ENT-16, ENT-32 |
| FEA-27 | BRQ-02 | BR-03 | ENT-31 |
| FEA-28 | NONE | BR-16 | ENT-33 |
| FEA-29 | NONE | BR-15, BR-20 | ENT-34 |
| FEA-30 | NONE | BR-15, BR-20 | ENT-35 |
| FEA-31 | NONE | BR-17 | ENT-36, ENT-35 |
| FEA-32 | NONE | NONE | ENT-37 |
| FEA-33 | BRQ-03 | NONE | ENT-38 |
| FEA-34 | BRQ-03 | NONE | ENT-39 |
| FEA-35 | NONE | NONE | ENT-40, ENT-41 |
| FEA-36 | BRQ-02, BRQ-04 | NONE | ENT-43 |

#### Compliance obligations to entities

| Obligation | Entities covered |
| --- | --- |
| NFR-CMP-02 | ENT-01, ENT-09, ENT-17, ENT-22, ENT-25, ENT-30, ENT-34, ENT-35 |
| NFR-CMP-03 | ENT-03 |
| NFR-CMP-04 | ENT-09, ENT-10, ENT-15, ENT-21, ENT-22 |
| NFR-CMP-06 | ENT-05, ENT-06, ENT-14, ENT-30, ENT-35, ENT-36 |

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| GAP-01 | NOT STATED: Source document version and date | Section 1 (Document details) | What is the official version and publication date of the docket? | NOT STATED | NOT STATED |
| GAP-02 | NOT STATED: OSG version number | Section 1 (Document details) | Which OSG version number should be recorded? | NOT STATED | NOT STATED |
| GAP-03 | NOT STATED: Total non-candidate user counts | NFR-SCA-01 | How many total registered employers, recruiters, consultants, TPOs, and admins are expected at full scale? | NOT STATED | NOT STATED |
| GAP-04 | NOT STATED: Peak concurrent users | NFR-SCA-02 | How many users must be supported concurrently at peak load? | NOT STATED | NOT STATED |
| GAP-05 | NOT STATED: Annual data growth rate | NFR-SCA-04 | What percentage annual growth is expected for profiles, jobs, and applications? | NOT STATED | NOT STATED |
| GAP-06 | NOT STATED: Maximum response time target | NFR-SCA-05 | What is the required maximum latency (e.g., p95/p99 seconds) at peak load? | NOT STATED | NOT STATED |
| GAP-07 | NOT STATED: Availability percentage | NFR-SCA-06 | What percentage uptime per month is required? | NOT STATED | NOT STATED |
| GAP-08 | NOT STATED: Applicable laws, regulations, or standards | NFR-CMP-01 | Which privacy, employment, payment, or security laws/standards apply? | NOT STATED | NOT STATED |
| GAP-09 | NOT STATED: Consent purpose and withdrawal mechanism | NFR-CMP-03 | What purposes require consent and how may a user withdraw consent? | NOT STATED | NOT STATED |
| GAP-10 | NOT STATED: Specific data retention periods | NFR-CMP-04 | How many months or years must each entity be retained before deletion or anonymisation? | NOT STATED | NOT STATED |
| GAP-11 | NOT STATED: Data residency / storage location | NFR-CMP-05 | In which country or region must Talentra data reside? | NOT STATED | NOT STATED |
| GAP-12 | NOT STATED: Encryption in transit requirement | NFR-SEC-03 | What encryption standards are required for data in transit? | NOT STATED | NOT STATED |
| GAP-13 | NOT STATED: Specific attacks to block and security tests | NFR-SEC-05 | Which threat classes and security tests are mandatory? | NOT STATED | NOT STATED |
| GAP-14 | NOT STATED: RPO and RTO values (missing Section 10) | NFR-SEC-06 | What are the maximum allowable data loss (RPO) and downtime (RTO) hours? | NOT STATED | NOT STATED |
| GAP-15 | NOT STATED: Supported UI device form factors | NFR-UX-01 | Must the platform support Web, Mobile, Tablet, or a subset? | NOT STATED | NOT STATED |
| GAP-16 | NOT STATED: Accessibility standard | NFR-UX-02 | Which WCAG level (A, AA, or AAA) is required? | NOT STATED | NOT STATED |
| GAP-17 | NOT STATED: Specific list of UI languages | NFR-UX-03 | Which languages must be supported in the UI translation table? | NOT STATED | NOT STATED |
| GAP-18 | NOT STATED: Ease-of-use targets | NFR-UX-04 | Are there target seconds or clicks for completing core user tasks? | NOT STATED | NOT STATED |
| GAP-19 | NOT STATED: Error help / user-facing messages | NFR-UX-06 | What error feedback must be shown to users when operations fail? | NOT STATED | NOT STATED |
| GAP-20 | NOT STATED: Tenant-configurable settings | NFR-MT-04 | Which settings may each organisation tenant customise? | NOT STATED | NOT STATED |
| GAP-21 | NOT STATED: Numeric values for licence and device limits | NFR-MT-06 | What are the default/plan limits for users per licence and devices per user? | NOT STATED | NOT STATED |
| GAP-22 | NOT STATED: Success measures for BRQ-01, BRQ-02, BRQ-03, BRQ-05 | Section 3.4 (BRQ-01, BRQ-02, BRQ-03, BRQ-05) | What numeric target and unit define success for consolidation, pipeline view, retention, and gig revenue? | NOT STATED | NOT STATED |
| GAP-23 | NOT STATED: Missing Sections 8 (KPIs), 10 (performance/RTO), and 12 (laptop loading) | p. 2, p. 6, p. 11 | Can the missing Sections 8, 10, and 12 of the docket be supplied? | NOT STATED | NOT STATED |
| GAP-24 | CONFLICTING: Section 7 prose says "Six are individual modules", but the table lists 8 individual modules (3 common + 8 individual = 11 total) | p. 6 (Section 7 Modules) | Should the prose be corrected to "eight individual modules"? | NOT STATED | NOT STATED |
| GAP-25 | CONFLICTING: Gig marketplace is listed as Phase 3 on p. 6 but scheduled in Phase 2 on p. 8 | MOD-06 | Does Gig marketplace belong to Phase 2 or Phase 3? | NOT STATED | NOT STATED |
| GAP-26 | CONFLICTING: Resume creation, self-assessment, and support tickets/FAQs are listed as "Core Workflows the Database Must Support" (p. 2) but classified as Tier 2 expected domains (p. 3) | FEA-04, FEA-05, FEA-35, FR-04, FR-05, FR-35 | Are these mandatory (Must) Tier 1 features or optional-if-justified (Should) Tier 2 features? | NOT STATED | NOT STATED |
| GAP-27 | NOT STATED: Workflow failure/exception paths | WF-01 to WF-11 | What must happen when each workflow step fails? | NOT STATED | NOT STATED |
| GAP-28 | NOT STATED: External integration boundary decisions (ownership, failure behaviour, idempotency, audit) | ACT-10 to ACT-18 (p. 5) | Which system is source of truth, and what are the failure, idempotency, and audit rules for each boundary? | NOT STATED | NOT STATED |
| GAP-29 | Missing link: NONE entries in Section 5 for FEA-02, FEA-05, FEA-07, FEA-09, FEA-13, FEA-14, FEA-15, FEA-20, FEA-22, FEA-23, FEA-24, FEA-25, FEA-28, FEA-29, FEA-30, FEA-31, FEA-32, FEA-33, FEA-34, FEA-35, FEA-36 | Section 5 | Which business requirements and business rules govern each unlinked feature? | NOT STATED | NOT STATED |

## 7. Text left out

| Source | What it covers | Why it was left out |
| --- | --- | --- |
| p. 1 | Hackathon metadata: duration (2 days), team size (3 to 5), engine (PostgreSQL or MySQL), confidentiality notice | Project dates/logistics and technology preference |
| p. 2 | Out-of-scope UI building, live external service integration, ETL/data migration | Explicitly out of scope |
| p. 2 | Sub-roles inside an employer organisation | Explicitly out of scope for this version |
| p. 2 | Note that teams decide whether gigs share core job/application model or separate subsystem | Design decision preference |
| p. 3 | Tier 3 reference domains (salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, feature flags) | Optional stretch coverage, not assigned to a module |
| p. 4 | Rule groups 1, 2 (naming/surrogate PKs/FK syntax), and 8 (physical object naming) | Database implementation/design conventions rather than functional requirements |
| p. 4 | Rule compliance checklist template | Deliverable tracking template |
| p. 5 | Laptop hardware specs (RAM, CPU, SSD, Docker, scripting language) and data generator deliverable | Environment/tooling preferences |
| p. 6–11 | Phase milestones, member assignments, backlogs B1–B82, and deliverables | Project schedule and execution plan |
| p. 12 | Closing motivational note ("Good luck") | Not a requirement |

## 8. Words and short forms

| Term | Meaning in this project |
| --- | --- |
| TPO | Placement Officer (campus and fresher hiring actor/role) |
| Gig | Short-duration, project-based work request with start/end window and fixed or rate-based price |
| Handoff reference | Reference linking an accepted gig application to the external fulfilment system |
| Tier 1 | Mandatory data domains that must be modelled |
| Tier 2 | Expected data domains that should be modelled, or whose omission must be justified |
| Tier 3 | Optional reference domains scored as additional coverage |
| E.164 | Standard international phone number format with country code |
| UTF-8 | Character encoding required for all text end to end |
| RTO | Recovery Time Objective (referenced as missing Section 10) |
| RPO | Recovery Point Objective (maximum allowable data loss; not stated) |
| PII | Personally identifiable information requiring encryption, tokenisation, or masking |
| KPI | Key Performance Indicator (referenced as missing Section 8) |

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-12-30 | First version | 218 counted items (Q1–Q12), 29 open gaps (Q23) added | Initial OSG population from Talentra-Database-Design-Hackathon-Docket.pdf | Gemini Helium (Medium), trial_3 |