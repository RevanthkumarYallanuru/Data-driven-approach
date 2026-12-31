# Feature discovery: Talentra

## 1. Document details

| Detail | Value |
| --- | --- |
| Project | Talentra: Database Design Hackathon (Northbridge Workforce Systems) |
| Source document | Talentra-Database-Design-Hackathon-Docket.pdf (version NOT STATED, date NOT STATED); competitor_research_notes.md (2026-12-31) |
| OSG version used | Requirement analysis: output schema graph (OSG), Dec 29, 2026 (unchanged mentor reference) |
| Prepared by | Gemini Helium (Medium), mentor_p3_trial_2 |
| Reviewed by | NOT REVIEWED |
| Document version | 1.0 |

## 2. Requirement in numbers

Talentra is an operational and analytical job search and demand management platform designed by Northbridge Workforce Systems to unify legacy hiring records across gig, staffing, permanent, campus, and consultant workflows at a full-scale target of 10 million candidate profiles. It serves candidates, gig workers, employers, recruiters, freelance consultants, placement officers (TPO), guests, and administrators. The biggest gap is that Sections 8, 10, and 12 referenced inside the Docket are missing from the PDF, alongside internal conflicts over module ownership/phase assignments, Core Workflows versus Tier 2 priority, and six competitor-benchmarked feature gaps against Naukri, Monster, and LinkedIn.

| ID | Count | Number |
| --- | --- | --- |
| Q1 | Modules | 12 |
| Q2 | Sub-modules | 8 |
| Q3 | Features | 38 |
| Q4 | Functional requirements | 38 |
| Q5 | Stakeholders | 10 |
| Q6 | Actors | 13 |
| Q7 | Roles | 9 |
| Q8 | Workflows | 12 |
| Q9 | Business requirements | 8 |
| Q10 | Business rules | 16 |
| Q11 | Data entities | 27 |
| Q12 | Non-functional requirements (Q13 to Q17 added) | 20 |
| Q13 | Scalability requirements | 2 |
| Q14 | Compliance requirements | 4 |
| Q15 | Security requirements | 6 |
| Q16 | User experience requirements | 3 |
| Q17 | Multi-tenancy requirements | 5 |
| Q18 | Laws and standards | 0 |
| Q19 | Total items (Q1 to Q12 added) | 211 |
| Q20 | Items STATED | 187 |
| Q21 | Items INFERRED | 7 |
| Q22 | Items CONFLICTING | 17 |
| Q23 | Open gaps | 28 |

## 3. Functional requirements

### 3.1 Modules and features (F1)

#### Modules and sub-modules (F1.1, F1.2)

| ID | Name | Belongs to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| MOD-01 | Master data | Whole system | STATED | Docket p.6, Sec 7 | Common module (Phase 1); omitted from Phase 1 B4–B23 design tasks until B60 seeding (see GAP-06) |
| MOD-02 | Profile | Whole system | STATED | Docket p.6, Sec 7 | Common module (Phase 1); owns candidate core profile, resumes, projects, assessments, activity logs |
| MOD-03 | Jobs and Applications | Whole system | STATED | Docket p.6, Sec 7 | Common module (Phase 1); owns job requirements, questionnaires, pipeline, search and history |
| MOD-04 | Administration | Whole system | STATED | Docket p.6, Sec 7; p.8 | Individual module (Phase 2, Member A); owns identity, roles, permissions, sessions (identity only), audit, consent, blocking |
| MOD-05 | Organisation and account | Whole system | STATED | Docket p.6, Sec 7; p.8 | Individual module (Phase 2, Member B); owns employer/client orgs, verification, recruiter mapping, hierarchy |
| MOD-06 | Gig marketplace | Whole system | CONFLICTING | Docket p.6, Sec 7; p.8 | Sec 7 module table (p.6) assigns Gig marketplace to Phase 3, whereas Milestone 7–10 (p.8) assigns it to Phase 2 (see GAP-04) |
| MOD-07 | Licences, seats, devices and sessions | Whole system | STATED | Docket p.6, Sec 7; p.9 | Individual module (Phase 3); owner listed as Assigned member on p.6 and Member A on p.9 (see GAP-05) |
| MOD-08 | Sourcing and consultant requests | Whole system | STATED | Docket p.6, Sec 7; p.9 | Individual module (Phase 3); owner listed as Assigned member on p.6 and Member B on p.9 (see GAP-05) |
| MOD-09 | Subscriptions, wallet, payments and download history | Whole system | STATED | Docket p.6, Sec 7; p.9 | Individual module (Phase 3); owner listed as Assigned member on p.6 and Member C on p.9 (see GAP-05) |
| MOD-10 | Notifications, preferences and community | Whole system | STATED | Docket p.6, Sec 7; p.10 | Phase 4 shared team module (table p.6 says Phase 3, Assigned member) |
| MOD-11 | Analytics layer and reporting marts | Whole system | STATED | Docket p.6, Sec 7; p.10 | Phase 4 shared team module; KPI definitions depend on missing Section 8 (see GAP-01) |
| MOD-12 | Optional stretch coverage (Tier 3) | Whole system | STATED | Docket p.3, Sec 4; p.6, Sec 7 | Optional domains not assigned to a core module; requires explicit justification if implemented |
| SUB-01 | Resume versions and templates | MOD-02 | CONFLICTING | Docket p.2, Sec 2; p.3, Sec 4 | Listed under Core Workflows (p.2) but classified as Tier 2 Expected domain (p.3) (see GAP-07) |
| SUB-02 | Assessments and courses | MOD-02 | CONFLICTING | Docket p.2, Sec 2; p.3, Sec 4 | Self-assessment is a Core Workflow (p.2) while assessments and course enrolments are Tier 2 (p.3) (see GAP-07) |
| SUB-03 | Blocking lists | MOD-04 | CONFLICTING | Docket p.2, Sec 2–3; p.3, Sec 4 | Blocking is a Core Workflow and mandatory rule (p.2) but classified as Tier 2 Expected domain (p.3) (see GAP-07) |
| SUB-04 | Support tickets and FAQs | MOD-10 | CONFLICTING | Docket p.2, Sec 2; p.3, Sec 4 | Listed as a Core Workflow (p.2) but classified as Tier 2 Expected domain (p.3) (see GAP-07) |
| SUB-05 | Community posts and reactions | MOD-10 | STATED | Docket p.3, Sec 4; p.6, Sec 7 | Tier 2 Expected domain assigned to MOD-10 |
| SUB-06 | Wallet and credits | MOD-09 | STATED | Docket p.3, Sec 4; p.6, Sec 7 | Tier 1 Mandatory domain within MOD-09 |
| SUB-07 | Subscriptions and payments | MOD-09 | STATED | Docket p.3, Sec 4; p.6, Sec 7 | Tier 1 Mandatory domain within MOD-09 |
| SUB-08 | Profile download history | MOD-09 | STATED | Docket p.3, Sec 4; p.6, Sec 7 | Tier 1 Mandatory domain within MOD-09 |

#### Features (F1.3)

| ID | Feature | Module | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| FEA-01 | Reference master data and lookup enumerations | MOD-01 | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG3 | Tier 1 Mandatory; covers cities, states, countries, skills, qualifications, industries, job roles, employment/work types, languages |
| FEA-02 | Multilingual UI translation keys | MOD-01 | STATED | Docket p.2, Sec 1; p.4, Sec 5 RG7 | INFERRED competitor parity edge: UTF-8 keyed translation tables exceed competitor notes (competitor_research_notes.md Sec 4) |
| FEA-03 | Candidate registration and authentication | MOD-02 | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Core Workflow and Tier 1 Mandatory; matches baseline registration across Naukri, Monster, LinkedIn (competitor_research_notes.md Sec 1–3) |
| FEA-04 | Candidate core profile management | MOD-02 | STATED | Docket p.3, Sec 4; competitor_research_notes.md Sec 1–4 | Tier 1 Mandatory; covers personal/contact, education, experience, skills, languages; INFERRED parity gaps vs Naukri IT skill versions, expected salary/notice period, LinkedIn endorsements (GAP-23, GAP-24, GAP-25) |
| FEA-05 | Candidate and gig project portfolio | MOD-02 | STATED | Docket p.3, Sec 4; p.6, Sec 7 | Tier 1 Mandatory; stores role, duration, outcome; aligns with Naukri project details (competitor_research_notes.md Sec 1) |
| FEA-06 | Resume creation, versions and templates | SUB-01 | CONFLICTING | Docket p.2, Sec 2; p.3, Sec 4 | Core Workflow vs Tier 2 conflict (GAP-07); matches Naukri Resume Maker & Monster Resume Builder (competitor_research_notes.md Sec 1–2) |
| FEA-07 | Candidate self-assessment and course enrolments | SUB-02 | CONFLICTING | Docket p.2, Sec 2; p.3, Sec 4 | Core Workflow vs Tier 2 conflict (GAP-07); no direct peer feature cited in competitor_research_notes.md |
| FEA-08 | Profile completion scoring | MOD-02 | STATED | Docket p.3, Sec 4; p.6, Sec 7 | Tier 2 Expected domain assigned to Profile module |
| FEA-09 | Profile view history and candidate activity log | MOD-02 | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG10 | Tier 2 Expected domain; append-only view history; aligns with Naukri search appearances (competitor_research_notes.md Sec 1) |
| FEA-10 | Employer and client organisation registration and verification | MOD-05 | STATED | Docket p.2, Sec 2; p.3, Sec 4; p.5, Sec 6 | Core Workflow and Tier 1 Mandatory; tax/registration ID verification boundary; lacks LinkedIn Company Page Life/culture tab (GAP-26) |
| FEA-11 | Organisation hierarchy, account admins and recruiter mapping | MOD-05 | STATED | Docket p.3, Sec 4; p.6, Sec 7; p.8 | Tier 1 Mandatory; effective-dated recruiter mapping; aligns with Naukri multi-user admin/sub-users (competitor_research_notes.md Sec 1) |
| FEA-12 | Job requirement posting and lifecycle management | MOD-03 | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Core Workflow and Tier 1 Mandatory; covers 8 job categories, publish state, consultant openness; matches Naukri/Monster+/LinkedIn postings (competitor_research_notes.md Sec 1–3) |
| FEA-13 | Job requirement questionnaires | MOD-03 | STATED | Docket p.2, Sec 2; p.6, Sec 7 | Core Workflow; matches Naukri custom screening questions & LinkedIn knock-out questions (competitor_research_notes.md Sec 1, Sec 3) |
| FEA-14 | Job search and candidate discovery | MOD-03 | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Core Workflow; Tier 2 history; competitor parity gap on Monster veteran/diversity filters (competitor_research_notes.md Sec 2, Sec 4; GAP-28) |
| FEA-15 | Job application and status pipeline tracking | MOD-03 | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Core Workflow and Tier 1 Mandatory (applied, shortlisted, interviewed, offered, joined, rejected); matches Naukri Response Manager (competitor_research_notes.md Sec 1) |
| FEA-16 | Shortlist and bookmark management | MOD-03 | STATED | Docket p.3, Sec 4; p.6, Sec 7 | Tier 2 Expected domain; aligns with LinkedIn Recruiter project folders (competitor_research_notes.md Sec 3) |
| FEA-17 | User, role and permission administration | MOD-04 | STATED | Docket p.2, Sec 3; p.6, Sec 7; p.8 | Tier 1 Mandatory; enforces 9 roles in DB/access layer; employer sub-roles explicitly out of scope |
| FEA-18 | Consent record management | MOD-04 | STATED | Docket p.3, Sec 4; p.10 | Tier 1 Mandatory; Phase 4 shared team item in B50 |
| FEA-19 | Audit trail and error logging | MOD-04 | STATED | Docket p.2, Sec 3; p.3, Sec 4; p.4, Sec 5 RG4 | Tier 1 Mandatory; append-only; INFERRED Talentra advantage over competitors (competitor_research_notes.md Sec 4) |
| FEA-20 | Entity blocking for users and companies | SUB-03 | CONFLICTING | Docket p.2, Sec 2–3; p.3, Sec 4 | Core Workflow/mandatory rule vs Tier 2 conflict (GAP-07); DB-enforced invisibility exceeds Monster hidden mode (competitor_research_notes.md Sec 2, Sec 4; GAP-27) |
| FEA-21 | Gig worker profile, availability and rate management | MOD-06 | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Tier 1 Mandatory; separate from perm/temp profile; INFERRED unique Talentra differentiator vs all 3 competitors (competitor_research_notes.md Sec 4) |
| FEA-22 | Gig request posting and one-way bidding | MOD-06 | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Tier 1 Mandatory; primary revenue category; start/end window and fixed/rate price; exceeds all 3 competitors (competitor_research_notes.md Sec 4) |
| FEA-23 | Gig assignment, external fulfilment handoff and earnings reconciliation | MOD-06 | STATED | Docket p.2, Sec 2; p.5, Sec 6 | Tier 1 Mandatory; stores handoff reference and external earnings (estimated, total, projected); unique vs competitors (competitor_research_notes.md Sec 4) |
| FEA-24 | Gig favourites, blacklists and post-completion ratings | MOD-06 | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Tier 1 Mandatory; requester-side lists and ratings; unique vs competitors (competitor_research_notes.md Sec 4) |
| FEA-25 | Subscription licence and seat allocation management | MOD-07 | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG9 | Tier 1 Mandatory; explicit max users and max devices per user; exceeds Naukri quota model (competitor_research_notes.md Sec 1, Sec 4) |
| FEA-26 | Device registration, active session limits and revocation | MOD-07 | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG9; p.9 | Tier 1 Mandatory; enforces limit at login; overlaps Administration identity-only sessions (GAP-08); unique vs competitors (competitor_research_notes.md Sec 4) |
| FEA-27 | Consultant sourcing requests and employer accept/decline | MOD-08 | STATED | Docket p.2, Sec 2–3; p.3, Sec 4 | Core Workflow and Tier 1 Mandatory; restricted to consultant-open jobs; exceeds all 3 competitors (competitor_research_notes.md Sec 4) |
| FEA-28 | Employer/recruiter sourcing and bulk outreach | MOD-08 | STATED | Docket p.2, Sec 2; p.9 | Core Workflow; bulk outreach batches and recipients; matches Naukri bulk outreach & Monster drip campaigns (competitor_research_notes.md Sec 1–2) |
| FEA-29 | Plans, subscription periods, renewals and cancellations | SUB-07 | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG10 | Tier 1 Mandatory; non-overlapping periods per licence; entitlements per plan |
| FEA-30 | Payment orders, invoices and refunds | SUB-07 | STATED | Docket p.3, Sec 4; p.5, Sec 6 | Tier 1 Mandatory; external payment gateway boundary; no card/bank data stored |
| FEA-31 | Wallet recharge, balance and credit consumption ledger | SUB-06 | STATED | Docket p.2, Sec 2; p.3, Sec 4; p.4, Sec 5 RG10 | Core Workflow and Tier 1 Mandatory; append-only ledger; aligns with Naukri credit allocation (competitor_research_notes.md Sec 1) |
| FEA-32 | Profile download history and credit deduction | SUB-08 | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG10 | Tier 1 Mandatory; append-only with actor, subject, timestamp, credit deduction; exceeds competitor audit detail (competitor_research_notes.md Sec 4) |
| FEA-33 | Notification, job alert, language and privacy preferences | MOD-10 | STATED | Docket p.3, Sec 4; p.6, Sec 7 | Tier 1 Mandatory; aligns with Monster privacy/alerts (competitor_research_notes.md Sec 2) |
| FEA-34 | Notifications delivery and referral tracking | MOD-10 | STATED | Docket p.2, Sec 2; p.3, Sec 4; p.5, Sec 6 | Core Workflow (notifications) and Tier 2 (referral tracking); external messaging provider boundary |
| FEA-35 | Support tickets and FAQs | SUB-04 | CONFLICTING | Docket p.2, Sec 2; p.3, Sec 4 | Core Workflow vs Tier 2 conflict (GAP-07) |
| FEA-36 | Community posts and reactions | SUB-05 | STATED | Docket p.3, Sec 4; p.10 | Tier 2 Expected domain assigned to MOD-10 |
| FEA-37 | Analytics star schema and KPI reporting marts | MOD-11 | CONFLICTING | Docket p.6, Sec 7; p.10 | Sec 7/p.10 require KPIs defined in Sec 8, which is missing from Docket PDF (GAP-01) |
| FEA-38 | Optional Tier 3 reference snapshots | MOD-12 | STATED | Docket p.3, Sec 4; p.5, Sec 6 | Optional stretch: salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, feature flags |

#### Functional requirements (F1.4, F1.5, F1.6)

| ID | Feature | The system shall | Priority | Acceptance criterion | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-01 | FEA-01 | Maintain reference lookup tables for geography, skills, qualifications, industries, job roles, employment/work types, languages and all fixed enumerations | Must | Lookup row exists with code, display name per UI language, active flag, and sort order; zero free-text enumerations | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG3 | Seeded in B60 |
| FR-02 | FEA-02 | Store UI string translations keyed by string identifier and language code in UTF-8 with defined fallback to default language | Must | Query returns translated label for key and language or falls back without exposing raw UI key | STATED | Docket p.4, Sec 5 RG7 | End-to-end UTF-8 |
| FR-03 | FEA-03 | Register candidates and authenticate user credentials while preventing recruiters from registering on a candidate's behalf | Must | Candidate self-registration creates account and credential hash; recruiter registration attempt is rejected and audited | STATED | Docket p.2, Sec 2–3 | Enforced in DB/access layer |
| FR-04 | FEA-04 | Store candidate personal, contact (E.164 phone + country, lowercase email), education, work experience, skills and languages | Must | Profile saves with valid E.164 phone, lowercase unique email, and RG6 sensitivity tag on every column | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG3, RG6 | Baseline parity noted in GAP-23 to GAP-25 |
| FR-05 | FEA-05 | Record candidate and gig projects with role, duration and outcome | Must | Project record validates end date is not earlier than start date | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG2–3 | Tier 1 Mandatory |
| FR-06 | FEA-06 | Store versioned candidate resumes and reusable templates | Should | Multiple resume versions link to one candidate profile with language recorded where known | CONFLICTING | Docket p.2, Sec 2; p.3, Sec 4 | Core Workflow vs Tier 2 (GAP-07) |
| FR-07 | FEA-07 | Record candidate self-assessments, scores and course enrolments | Should | Assessment score stores fixed-precision decimal within stated range tied to candidate | CONFLICTING | Docket p.2, Sec 2; p.3, Sec 4 | Core Workflow vs Tier 2 (GAP-07) |
| FR-08 | FEA-08 | Calculate and store a candidate profile completion score | Should | Score updates as fixed-precision decimal within stated range when profile sections change | STATED | Docket p.3, Sec 4 | Tier 2 Expected |
| FR-09 | FEA-09 | Record append-only profile view events and candidate activity events (login, profile update, resume download) | Should | View row stores actor, subject, and UTC timestamp; UPDATE/DELETE denied to app user | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG10 | Append-only |
| FR-10 | FEA-10 | Register employer/client organisations with locations, tax/registration identifiers and external verification status | Must | Organisation stores tax/reg ID as text with country and type code plus verification status from external boundary | STATED | Docket p.3, Sec 4; p.5, Sec 6 | External verification |
| FR-11 | FEA-11 | Maintain organisation hierarchy, account administrators, account status and effective-dated recruiter mappings | Must | Recruiter mapping links recruiter to employer organisation with non-overlapping effective dates | STATED | Docket p.3, Sec 4; p.8, B34 | Owned by MOD-05 |
| FR-12 | FEA-12 | Create, publish, update and close job requirements across all eight job categories including consultant openness flag | Must | Job requirement stores positions, requirements, publish state, consultant openness, and min salary <= max salary check | STATED | Docket p.2, Sec 2; p.3, Sec 4; p.4, Sec 5 RG2 | 8 categories |
| FR-13 | FEA-13 | Attach screening questionnaires to job requirements | Must | Questionnaire links to a valid job requirement and captures structured questions | STATED | Docket p.2, Sec 2; p.6, Sec 7 | Core Workflow |
| FR-14 | FEA-14 | Support job search by candidates and candidate discovery by employers/recruiters while excluding blocked parties | Must | Search excludes any candidate who has blocked the querying employer, recruiter, or consultant | STATED | Docket p.2, Sec 2–3 | DB-enforced invisibility |
| FR-15 | FEA-15 | Track candidate job applications through applied, shortlisted, interviewed, offered, joined and rejected states | Must | Application state transitions persist with UTC timestamp and audit fields | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Full pipeline |
| FR-16 | FEA-16 | Save employer/recruiter shortlists and bookmarks for candidates | Should | Shortlist entry links actor, job requirement (where applicable), and candidate without duplicates | STATED | Docket p.3, Sec 4; p.6, Sec 7 | Tier 2 Expected |
| FR-17 | FEA-17 | Manage users, roles and permissions enforcing role privileges in the database or access layer | Must | Unauthorized role query returns zero rows or permission error; tested in B79 | STATED | Docket p.2, Sec 3; p.11, B79 | 9 roles |
| FR-18 | FEA-18 | Store user consent records linked to user accounts | Must | Consent record captures user ID, purpose, granted timestamp, and audit columns | STATED | Docket p.3, Sec 4; p.10, B50 | Withdrawal GAP-13 |
| FR-19 | FEA-19 | Record every sensitive action and system error in append-only audit and error logs | Must | Application user cannot UPDATE or DELETE audit records; sensitive actions emit row | STATED | Docket p.2, Sec 3; p.3, Sec 4; p.4, Sec 5 RG4 | Append-only |
| FR-20 | FEA-20 | Maintain blocking lists enabling candidates to block employers, recruiters and consultants | Must | When blocking entry is active, blocked party cannot read the blocking candidate's profile or contact | CONFLICTING | Docket p.2, Sec 2–3; p.3, Sec 4 | Mandatory rule vs Tier 2 (GAP-07) |
| FR-21 | FEA-21 | Maintain a dedicated gig worker profile storing availability, service offerings and charge rates separate from permanent/temporary profiles | Must | Gig worker profile stores money charge rate with currency code and availability windows | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Separate profile |
| FR-22 | FEA-22 | Publish short-duration gig requests with start/end window and fixed or rate-based price supporting one-way worker applications | Must | End date >= start date check enforced; requester accepts/rejects; reverse bidding disallowed | STATED | Docket p.2, Sec 2 | One-way bidding |
| FR-23 | FEA-23 | Store gig assignment handoff references, reconciled statuses and external earnings figures (estimated, total, projected) | Must | Handoff ref links to external fulfilment boundary; overlapping gig windows for same worker rejected | STATED | Docket p.2, Sec 2; p.5, Sec 6; p.8, B35 | External boundary |
| FR-24 | FEA-24 | Store requester favourite lists, blacklists and post-completion ratings for gig workers | Must | Rating attaches only to a completed gig assignment; favourite/blacklist links requester to gig worker | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Tier 1 Mandatory |
| FR-25 | FEA-25 | Manage subscription licences specifying positive-integer max users and max devices per user with seat allocation | Must | Check constraints enforce max_users > 0 and max_devices_per_user > 0; concurrent seat allocation locked transactionally | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG2, RG9 | DB concurrency |
| FR-26 | FEA-26 | Register user devices, track active sessions and enforce device limits at login with auditable revocation | Must | Login exceeding active device limit fails and writes audit row; expired/revoked sessions excluded from count | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG2, RG9 | Login-time check |
| FR-27 | FEA-27 | Submit consultant sourcing requests and record employer accept/decline decisions only for consultant-open job requirements | Must | Request targeting a job requirement not open to consultants is rejected by DB/access layer | STATED | Docket p.2, Sec 2–3; p.9, B46 | Openness rule |
| FR-28 | FEA-28 | Create bulk outreach batches and track outreach recipients per candidate and recruiter | Must | Batch links sender, requirement, and recipient rows with credit consumption linked to wallet ledger | STATED | Docket p.2, Sec 2; p.9, B37 | Core Workflow |
| FR-29 | FEA-29 | Manage plans, entitlements, subscription periods, renewals and cancellations with non-overlapping periods per licence | Must | Constraint/exclusion prevents overlapping subscription periods for the same licence | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG10; p.9, B47 | No overlap |
| FR-30 | FEA-30 | Record payment orders, statuses, invoices and refunds via the external payment gateway without storing card or bank details | Must | Payment record stores external reference, money + currency, status; zero card/bank PAN columns | STATED | Docket p.3, Sec 4; p.5, Sec 6 | External boundary |
| FR-31 | FEA-31 | Maintain wallet balances and append-only ledger entries for recharges, postings, profile downloads and outreach credit deductions | Must | Corrections insert new referencing entry; UPDATE/DELETE on ledger denied to app user | STATED | Docket p.2, Sec 2; p.3, Sec 4; p.4, Sec 5 RG10 | Append-only |
| FR-32 | FEA-32 | Record append-only profile download events linking actor, candidate, UTC timestamp and credit deduction | Must | Download row stores actor, subject, UTC timestamp, and ledger reference when credits apply | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG10 | Append-only |
| FR-33 | FEA-33 | Store user preferences for notifications, job alerts, UI language and privacy settings | Must | Preferences link to user account and default language lookup key | STATED | Docket p.3, Sec 4; p.6, Sec 7 | Tier 1 Mandatory |
| FR-34 | FEA-34 | Record notification delivery statuses (email, SMS, messaging app) and referral tracking events | Must | Delivery row records channel, status, and timestamp without retaining bodies longer than required for audit | STATED | Docket p.2, Sec 2; p.5, Sec 6 | High-volume write |
| FR-35 | FEA-35 | Store support tickets and FAQs for platform users | Should | Ticket tracks creator, status, and UTC timestamps; FAQ links to UI language | CONFLICTING | Docket p.2, Sec 2; p.3, Sec 4 | Core Workflow vs Tier 2 (GAP-07) |
| FR-36 | FEA-36 | Store community posts and reactions linked to user accounts | Could | Reaction links user to post without duplicate active reaction of same type | STATED | Docket p.3, Sec 4; p.10, B48 | Tier 2 Expected |
| FR-37 | FEA-37 | Provide star schema dimensions, facts and aggregates for platform KPIs prefixed distinctly from transactional tables | Should | Analytical objects follow RG8 prefixing and support KPI refresh rules | CONFLICTING | Docket p.4, Sec 5 RG8; p.6, Sec 7; p.10, B49 | Sec 8 KPIs missing (GAP-01) |
| FR-38 | FEA-38 | Optionally store Tier 3 salary benchmarks, company ratings, trending job snapshots, dashboard aggregates and feature flags | Could | Reference data carries source attribution and refresh date when implemented | STATED | Docket p.3, Sec 4; p.5, Sec 6 | Optional stretch |

### 3.2 Roles and actors (F2)

#### Stakeholders (F2.1)

| ID | Stakeholder | Status | Source | Note |
| --- | --- | --- | --- | --- |
| STK-01 | Candidates (permanent, temporary, fresher, apprentice) | STATED | Docket p.2, Sec 1–2 | Seek jobs, build profiles/resumes, control blocking |
| STK-02 | Gig workers | STATED | Docket p.2, Sec 2 | Short-duration project workers with separate profiles |
| STK-03 | Employers and client organisations | STATED | Docket p.2, Sec 1–2 | Post job/gig requirements, hire, buy plans/credits |
| STK-04 | Recruiters | STATED | Docket p.2, Sec 1–3 | Manage assigned company requirements and source candidates |
| STK-05 | Freelance consultants | STATED | Docket p.2, Sec 1–3 | Source candidates for consultant-open job requirements |
| STK-06 | Placement Officers (TPO) | STATED | Docket p.2, Sec 1, Sec 3 | Campus and fresher hiring coordination |
| STK-07 | Platform administrators (Super Admin, Admin, Account Admin) | STATED | Docket p.2, Sec 1, Sec 3 | Govern users, accounts, licences, audits |
| STK-08 | Northbridge Workforce Systems | STATED | Docket p.1; p.2, Sec 1 | Platform sponsor replacing legacy systems |
| STK-09 | Hackathon evaluation panel | STATED | Docket p.2, Sec 1; p.5, Sec 6 | Defends and reviews schema, benchmarks, compliance |
| STK-10 | External integration system owners | INFERRED | Docket p.5, Sec 6 | Owners of payment, identity, tax, gig fulfilment, legacy, messaging, mapping and review systems |

#### Actors (F2.2, F2.3, F2.6)

| ID | Actor | Actor type | Roles held | Goal | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ACT-01 | Candidate | Person | ROL-05 | Build profile/resume, search and apply for jobs, block unwanted parties | STATED | Docket p.2, Sec 2–3 | Permanent, temporary, fresher, apprentice |
| ACT-02 | Gig worker | Person | ROL-05 | Maintain gig profile, apply to gig requests, receive ratings and earnings refs | INFERRED | Docket p.2, Sec 2 | Separate profile stated on p.2; not named as separate role in Sec 3 |
| ACT-03 | Employer | Person | ROL-06 | Verify organisation, post jobs/gigs, manage consultants, fund wallet | STATED | Docket p.2, Sec 2–3 | Client/requester organisation user |
| ACT-04 | Recruiter | Person | ROL-07 | Work assigned company jobs, source and outreach candidates, shortlist | STATED | Docket p.2, Sec 2–3 | Scoped to own company |
| ACT-05 | Consultant | Person | ROL-08 | Request to source on consultant-open jobs and submit shortlists | STATED | Docket p.2, Sec 2–3 | Freelance recruiter |
| ACT-06 | Placement Officer (TPO) | Person | ROL-09 | Coordinate campus and fresher hiring | STATED | Docket p.2, Sec 2–3 | Detailed TPO workflow rights NOT STATED |
| ACT-07 | Super Admin | Person | ROL-01 | Platform-wide administration and audit oversight | STATED | Docket p.2, Sec 3 | Exact permission delta vs Admin NOT STATED |
| ACT-08 | Admin | Person | ROL-02 | Operational user, content, support and verification administration | STATED | Docket p.2, Sec 3 | Exact permission delta vs Super Admin NOT STATED |
| ACT-09 | Account Admin | Person | ROL-03 | Manage organisation account profile, status, hierarchy and licences | STATED | Docket p.2, Sec 3; p.3, Sec 4 | Tenant-level administrator |
| ACT-10 | Guest | Person | ROL-04 | Browse public job information and FAQs before sign-in | STATED | Docket p.2, Sec 3 | Unauthenticated user |
| ACT-11 | Payment gateway | External system | NOT APPLICABLE | Process payment orders, refunds and emit transaction status | STATED | Docket p.5, Sec 6 | No card/bank data stored in Talentra |
| ACT-12 | Gig fulfilment system | External system | NOT APPLICABLE | Execute accepted gigs and send reconciled status and earnings | STATED | Docket p.2, Sec 2; p.5, Sec 6 | External source of truth for fulfilment/earnings |
| ACT-13 | Scheduled retention and sync job | Scheduled job | NOT APPLICABLE | Execute inactivity retention, legacy periodic sync and aggregate refreshes | INFERRED | Docket p.4, Sec 5 RG4; p.5, Sec 6; p.10, B58 | Derived from RG4 scheduled process and Sec 6 periodic sync |

#### Roles (F2.4)

| ID | Role | Status | Source | Note |
| --- | --- | --- | --- | --- |
| ROL-01 | Super Admin | STATED | Docket p.2, Sec 3 | Highest platform privilege |
| ROL-02 | Admin | STATED | Docket p.2, Sec 3 | Platform operations administrator |
| ROL-03 | Account Admin | STATED | Docket p.2, Sec 3; p.3, Sec 4 | Organisation account administrator |
| ROL-04 | Guest | STATED | Docket p.2, Sec 3 | Unauthenticated visitor |
| ROL-05 | Candidate | STATED | Docket p.2, Sec 3 | Job seeker (and gig worker profile holder) |
| ROL-06 | Employer | STATED | Docket p.2, Sec 3 | Employer / client organisation user (sub-roles out of scope) |
| ROL-07 | Recruiter | STATED | Docket p.2, Sec 3 | Scoped strictly to own company's assigned requirements |
| ROL-08 | Consultant | STATED | Docket p.2, Sec 3 | Restricted to consultant-open job requirements |
| ROL-09 | Placement Officer (TPO) | STATED | Docket p.2, Sec 3 | Campus and fresher placement role |

#### Permissions (F2.5)

| Role | Feature | Permission | Source |
| --- | --- | --- | --- |
| ROL-01 | FEA-17 | View, Create, Edit, Approve, Delete | Docket p.2, Sec 3 |
| ROL-01 | FEA-19 | View | Docket p.2, Sec 3; p.4, Sec 5 RG4 |
| ROL-01 | FEA-25 | View, Create, Edit, Approve | Docket p.3, Sec 4 |
| ROL-02 | FEA-10 | View, Approve | Docket p.2, Sec 2–3 |
| ROL-02 | FEA-35 | View, Edit, Approve | Docket p.2, Sec 2–3 |
| ROL-03 | FEA-11 | View, Create, Edit | Docket p.3, Sec 4 |
| ROL-03 | FEA-25 | View, Edit | Docket p.3, Sec 4 |
| ROL-03 | FEA-26 | View, Delete | Docket p.4, Sec 5 RG9 |
| ROL-04 | FEA-14 | View | Docket p.2, Sec 3 |
| ROL-04 | FEA-35 | View | Docket p.2, Sec 2–3 |
| ROL-05 | FEA-03 | Create | Docket p.2, Sec 2 |
| ROL-05 | FEA-04 | View, Create, Edit | Docket p.2, Sec 2 |
| ROL-05 | FEA-06 | View, Create, Edit, Delete | Docket p.2, Sec 2 |
| ROL-05 | FEA-07 | View, Create | Docket p.2, Sec 2 |
| ROL-05 | FEA-14 | View | Docket p.2, Sec 2 |
| ROL-05 | FEA-15 | View, Create | Docket p.2, Sec 2 |
| ROL-05 | FEA-20 | View, Create, Delete | Docket p.2, Sec 3 |
| ROL-05 | FEA-21 | View, Create, Edit | Docket p.2, Sec 2 |
| ROL-05 | FEA-22 | View, Create | Docket p.2, Sec 2 |
| ROL-06 | FEA-10 | View, Create, Edit | Docket p.2, Sec 2 |
| ROL-06 | FEA-12 | View, Create, Edit | Docket p.2, Sec 2 |
| ROL-06 | FEA-13 | View, Create, Edit | Docket p.2, Sec 2 |
| ROL-06 | FEA-22 | View, Create, Edit, Approve | Docket p.2, Sec 2 |
| ROL-06 | FEA-24 | View, Create, Edit | Docket p.2, Sec 2 |
| ROL-06 | FEA-27 | View, Approve | Docket p.2, Sec 2 |
| ROL-06 | FEA-31 | View, Create | Docket p.2, Sec 2 |
| ROL-07 | FEA-12 | View, Edit | Docket p.2, Sec 3 |
| ROL-07 | FEA-15 | View, Edit | Docket p.2, Sec 2–3 |
| ROL-07 | FEA-28 | View, Create | Docket p.2, Sec 2 |
| ROL-07 | FEA-32 | View, Create | Docket p.3, Sec 4 |
| ROL-08 | FEA-12 | View | Docket p.2, Sec 3 |
| ROL-08 | FEA-27 | View, Create | Docket p.2, Sec 2–3 |
| ROL-09 | FEA-14 | View | Docket p.2, Sec 2–3 |
| ROL-09 | FEA-15 | View | Docket p.2, Sec 2–3 |

### 3.3 Workflows (F3)

#### Workflows (F3.1, F3.2, F3.6)

| ID | Workflow | Trigger | End state | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01 | Candidate onboarding, profile, resume and self-assessment | Candidate starts registration | Active candidate account with profile, resume version and optional assessment | STATED | Docket p.2, Sec 2 | Core Workflow 1 |
| WF-02 | Job search, application and status tracking | Candidate searches published jobs | Application progresses through pipeline to joined or rejected | STATED | Docket p.2, Sec 2 | Core Workflow 2 |
| WF-03 | Employer registration, verification and job posting | Employer submits org registration | Verified organisation publishes job requirement | STATED | Docket p.2, Sec 2 | Core Workflow 3 |
| WF-04 | Job questionnaire creation and response | Employer creates job requirement | Screening questionnaire attached and answered on apply | STATED | Docket p.2, Sec 2 | Core Workflow 4 |
| WF-05 | Candidate sourcing and bulk outreach | Employer or recruiter starts candidate search | Shortlist built, profile downloads logged, bulk outreach batch dispatched | STATED | Docket p.2, Sec 2 | Core Workflow 5 |
| WF-06 | Consultant sourcing request and employer decision | Consultant views consultant-open job | Employer accepts or declines sourcing request | STATED | Docket p.2, Sec 2–3 | Core Workflow 6 |
| WF-07 | Blocking users and companies | Candidate selects entity to block | Blocked employer/recruiter/consultant cannot see candidate | STATED | Docket p.2, Sec 2–3 | Core Workflow 7 |
| WF-08 | Wallet recharge and credit consumption | Employer initiates wallet recharge or chargeable action | Append-only ledger updated with recharge or credit deduction | STATED | Docket p.2, Sec 2 | Core Workflow 8 |
| WF-09 | Notifications and job alerts | Alert trigger or preference update | Delivery status recorded via messaging provider | STATED | Docket p.2, Sec 2 | Core Workflow 9 |
| WF-10 | Support tickets and FAQs | User submits ticket or reads FAQ | Ticket tracked to closure or FAQ viewed | STATED | Docket p.2, Sec 2 | Core Workflow 10 |
| WF-11 | Gig request posting, one-way bidding, fulfilment handoff and rating | Employer posts gig request | Gig fulfilled externally, earnings reconciled, requester rates worker | STATED | Docket p.2, Sec 2 | Distinct gig workflow |
| WF-12 | Licensed user login with device and active-session limit check | User submits login credentials | Active session issued within licence device limit or denied and audited | STATED | Docket p.4, Sec 5 RG9 | Concurrency control |

#### Steps (F3.3, F3.4, F3.5)

| Step | Action | Actor | Feature | Decision | Exception | Source |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01.1 | Register candidate account and grant consent | ACT-01 | FEA-03 | If email exists, reject duplicate | Recruiter attempting self-reg on behalf of candidate is blocked and audited | Docket p.2, Sec 2–3 |
| WF-01.2 | Complete core profile, education, experience, skills and languages | ACT-01 | FEA-04 | None | Missing mandatory fields prevent completion score threshold | Docket p.3, Sec 4 |
| WF-01.3 | Create resume version and complete self-assessment | ACT-01 | FEA-06 | None | Invalid score range rejected by check constraint | Docket p.2, Sec 2 |
| WF-02.1 | Search published job requirements | ACT-01 | FEA-14 | None | Invalid filter values return zero results | Docket p.2, Sec 2 |
| WF-02.2 | Submit job application | ACT-01 | FEA-15 | If questionnaire attached, require responses | Closed job rejects new application | Docket p.2, Sec 2 |
| WF-02.3 | Update application pipeline status | ACT-04 | FEA-15 | Advance to shortlisted, interviewed, offered, joined or rejected | Unassigned recruiter denied access | Docket p.2, Sec 3 |
| WF-03.1 | Register organisation with tax and registration identifiers | ACT-03 | FEA-10 | External verification pass or fail | External verification downtime queues pending status | Docket p.5, Sec 6 |
| WF-03.2 | Publish job requirement with consultant openness flag | ACT-03 | FEA-12 | Open to consultants = Yes or No | Min salary > max salary rejected by check constraint | Docket p.4, Sec 5 RG2 |
| WF-04.1 | Attach screening questionnaire to job requirement | ACT-03 | FEA-13 | None | Invalid job requirement ID rejected by FK constraint | Docket p.2, Sec 2 |
| WF-05.1 | Search candidates excluding blocked profiles | ACT-04 | FEA-14 | If candidate blocked actor, omit from result | Attempt to view blocked candidate fails silently/denied | Docket p.2, Sec 3 |
| WF-05.2 | Download candidate profile and record credit deduction | ACT-04 | FEA-32 | If wallet credits sufficient, deduct and log; else reject | Insufficient balance blocks download | Docket p.2, Sec 2; p.4, Sec 5 RG10 |
| WF-05.3 | Send bulk outreach batch to recipients | ACT-04 | FEA-28 | None | Failed delivery recorded in notification log | Docket p.2, Sec 2; p.5, Sec 6 |
| WF-06.1 | Submit sourcing request on consultant-open job | ACT-05 | FEA-27 | If job open to consultants, accept request; else reject | Non-open job triggers access error | Docket p.2, Sec 3 |
| WF-06.2 | Accept or decline consultant sourcing request | ACT-03 | FEA-27 | Accepted unlocks sourcing shortlist; declined closes request | Audit event recorded | Docket p.2, Sec 2 |
| WF-07.1 | Add employer, recruiter or consultant to blocking list | ACT-01 | FEA-20 | None | Duplicate active block prevented | Docket p.2, Sec 3 |
| WF-07.2 | Enforce invisibility on subsequent searches and views | ACT-04 | FEA-20 | If active block exists, exclude candidate | Audited on bypass attempt | Docket p.2, Sec 3 |
| WF-08.1 | Initiate wallet recharge via payment gateway | ACT-03 | FEA-30 | Payment succeeded or failed | Gateway outage leaves order pending with idempotency key | Docket p.5, Sec 6 |
| WF-08.2 | Append credit entry to wallet ledger | ACT-11 | FEA-31 | None | Direct UPDATE/DELETE on ledger denied | Docket p.4, Sec 5 RG10 |
| WF-09.1 | Configure notification and job alert preferences | ACT-01 | FEA-33 | None | Unknown language key falls back to default | Docket p.4, Sec 5 RG7 |
| WF-09.2 | Dispatch alert and record delivery status | ACT-13 | FEA-34 | Delivery succeeded or failed | Provider failure records failed status without losing audit row | Docket p.5, Sec 6 |
| WF-10.1 | Create support ticket or browse FAQs | ACT-01 | FEA-35 | None | Guest limited to viewing FAQs | Docket p.2, Sec 2–3 |
| WF-11.1 | Post gig request with window and fixed/rate price | ACT-03 | FEA-22 | None | End date < start date rejected by check constraint | Docket p.2, Sec 2 |
| WF-11.2 | Submit one-way gig application | ACT-02 | FEA-22 | Worker availability check; overlapping gig window rejected | Reverse bidding disallowed | Docket p.2, Sec 2; p.8, B35 |
| WF-11.3 | Accept gig application and hand off to external fulfilment | ACT-03 | FEA-23 | Store handoff reference | External fulfilment outage holds reconciliation state | Docket p.2, Sec 2; p.5, Sec 6 |
| WF-11.4 | Reconcile external earnings and rate completed gig | ACT-12 | FEA-24 | Rating allowed only after completion | Duplicate event prevented by idempotency | Docket p.2, Sec 2; p.5, Sec 6 |
| WF-12.1 | Validate credentials and count active sessions vs licence device limit | ACT-04 | FEA-26 | Active sessions < max_devices_per_user allows login; else deny | Limit breach denied and recorded in audit trail | Docket p.4, Sec 5 RG9 |

### 3.4 Business requirements and rules (F4)

#### Business requirements (F4.1, F4.2)

| ID | Business requirement | Success measure | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| BRQ-01 | Consolidate fragmented legacy job, candidate and application records into a single hiring pipeline view | NOT STATED | STATED | Docket p.2, Sec 1 | Quantitative adoption/migration target missing (see GAP-20) |
| BRQ-02 | Improve candidate retention compared to existing legacy channels | NOT STATED | STATED | Docket p.2, Sec 1 | Retention target % missing (see GAP-21) |
| BRQ-03 | Support transactional workflows and analytics at full-scale target | 10 million candidate profiles, 1 million job requirements, 100 million applications (extrapolated from laptop seed) | STATED | Docket p.2, Sec 1; p.5, Sec 6 | Measured at laptop scale first |
| BRQ-04 | Operate gig and project-based work as the primary revenue category with external fulfilment handoff | NOT STATED | STATED | Docket p.2, Sec 2 | Target revenue %/amount missing (see GAP-22) |
| BRQ-05 | Exceed competitive profile and employer data coverage across three benchmark platforms | Comparison completed against Naukri, Monster and LinkedIn | STATED | Docket p.3, Sec 4 | Evidence in competitor_research_notes.md |
| BRQ-06 | Enforce mandatory data standards across the schema and defend deviations | 100% of RG1–RG10 rows completed in rule compliance table (complies or justified deviation) | STATED | Docket p.4, Sec 5 | Undocumented deviation scored as defect |
| BRQ-07 | Provide multilingual UI data support end to end | UTF-8 storage and keyed translation table; target language count NOT STATED | STATED | Docket p.2, Sec 1; p.4, Sec 5 RG7 | Language list missing (see GAP-18) |
| BRQ-08 | Validate seed data, query performance baseline, security and backup/restore at laptop scale | 1 million candidate profiles, 100,000 job requirements, 5 million applications seeded and verified | STATED | Docket p.5, Sec 6; p.11, B60–B82 | Gate 2 sign-off |

#### Business rules (F4.3 to F4.6)

| ID | Business rule | Condition | Outcome | Rule exception | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BR-01 | Recruiter job-requirement scoping | Recruiter queries or updates job requirement | Access allowed only for requirements assigned to their own company | NOT APPLICABLE | STATED | Docket p.2, Sec 3 | Enforced in DB/access layer |
| BR-02 | Consultant openness restriction | Consultant queries or requests to source a job requirement | Allowed only when requirement is marked open to consultants | NOT APPLICABLE | STATED | Docket p.2, Sec 3; p.9, B46 | Enforced in DB/access layer |
| BR-03 | Candidate blocking invisibility | Active blocking entry exists between candidate and employer, recruiter or consultant | Blocked party must not see that candidate | NOT APPLICABLE | STATED | Docket p.2, Sec 3; p.10, B59 | Core confidentiality rule |
| BR-04 | No recruiter-initiated candidate registration | Recruiter attempts to create candidate account | Action rejected; recruiter may only contact candidates | NOT APPLICABLE | STATED | Docket p.2, Sec 3 | Enforced in DB/access layer |
| BR-05 | Database/access-layer privilege enforcement | Any actor accesses protected data | Privilege enforced in DB or access layer, never UI only | NOT APPLICABLE | STATED | Docket p.2, Sec 3 | Verified by B79 |
| BR-06 | Gig one-way bidding only | Gig request is open for applications | Gig workers apply; requester accepts or rejects; bids do not flow both ways | NOT APPLICABLE | STATED | Docket p.2, Sec 2 | Distinct gig rule |
| BR-07 | Non-overlapping gig windows per worker | Gig assignment created for a gig worker | Overlapping start/end windows for the same worker are rejected | NOT APPLICABLE | STATED | Docket p.8, B35 | Enforced in DB |
| BR-08 | Separate gig worker profile | Worker offers gig services | Profile maintained separately from permanent and temporary candidate profile | NOT APPLICABLE | STATED | Docket p.2, Sec 2 | Holds availability, offerings, rates |
| BR-09 | External gig fulfilment and earnings boundary | Gig application is accepted | Platform stores handoff reference, reconciled status and external earnings; does not execute fulfilment | NOT APPLICABLE | STATED | Docket p.2, Sec 2; p.5, Sec 6 | Integration boundary |
| BR-10 | Append-only audit trail | Sensitive action or revocation occurs | Row appended; application users cannot update or delete | NOT APPLICABLE | STATED | Docket p.2, Sec 3; p.4, Sec 5 RG4 | Tamper-evident audit |
| BR-11 | Append-only payment and wallet ledgers | Payment, refund or credit event occurs | Correction recorded as new referencing entry, never an update | NOT APPLICABLE | STATED | Docket p.4, Sec 5 RG10 | Financial integrity |
| BR-12 | Append-only view and download history | Profile is viewed or downloaded | Row appended with actor, subject, UTC timestamp and credit deduction where applicable | NOT APPLICABLE | STATED | Docket p.4, Sec 5 RG10 | Audit + billing traceability |
| BR-13 | Non-overlapping subscription periods | Subscription period created or updated | Periods must not overlap for the same licence | NOT APPLICABLE | STATED | Docket p.4, Sec 5 RG10; p.9, B47 | Constraint or exclusion rule |
| BR-14 | Positive-integer licence limits | Licence record stored | Max users and max devices per user enforced as positive integers via check constraints | NOT APPLICABLE | STATED | Docket p.4, Sec 5 RG9 | Explicit columns |
| BR-15 | Active session device limit enforcement | User logs in | Active sessions (excluding expired/revoked) must not exceed licence device limit; excess logged in audit trail | Expired or revoked sessions excluded from count | STATED | Docket p.4, Sec 5 RG2, RG9 | Concurrent login safe |
| BR-16 | Standard naming, domain, nullability, UTF-8 and sensitivity rules | Any schema object or column is created | Must comply with RG1–RG8 (snake_case, singular table, surrogate PK, E.164 phone, money+currency, lookup enums, UTC timestamps, RG6 tags) | Justified deviation logged in compliance table | STATED | Docket p.4, Sec 5 RG1–RG8 | Mandatory baseline |

### 3.5 Data entities (F5)

#### Entities (F5.1, F5.2, F5.4, F5.5, F5.6)

| ID | Entity | Key attributes | Stages | Data source | Sensitivity | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ENT-01 | user_account | id, email, phone_e164, country_code, status, created_at | Active, Inactive, Deleted | User entry | Personal | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG3 | Core identity entity |
| ENT-02 | credential | id, user_account_id, password_hash, hash_algorithm, updated_at | Active, Revoked | User entry | Sensitive | STATED | Docket p.3, Sec 4; p.10, B50, B56 | Never store clear-text password |
| ENT-03 | role_permission | id, role_code, feature_code, permission_code, is_active | Active, Inactive | User entry | Internal | STATED | Docket p.2, Sec 3; p.8, B27 | Drives DB/access control |
| ENT-04 | consent_record | id, user_account_id, purpose_code, granted_at, withdrawn_at | Granted, Withdrawn | User entry | Personal | STATED | Docket p.3, Sec 4; p.10, B50 | Withdrawal flow NOT STATED (GAP-13) |
| ENT-05 | blocking_entry | id, blocker_candidate_id, blocked_party_type, blocked_party_id, is_active | Active, Removed | User entry | Personal | STATED | Docket p.2, Sec 3; p.10, B50, B59 | Enforces invisibility |
| ENT-06 | candidate_profile | id, user_account_id, full_name, preferred_language, completion_score, privacy_setting | Draft, Active, Inactive, Deleted | User entry | Personal | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG3 | Lacks confidential anonymous mode flag (GAP-27) |
| ENT-07 | candidate_qualification_experience | id, candidate_profile_id, education, employer_name, role_title, start_date, end_date, skill_id | Active, Archived | User entry | Personal | STATED | Docket p.3, Sec 4; competitor_research_notes.md Sec 1–4 | Lacks IT skill versions/last used, expected salary/notice period, endorsements (GAP-23 to GAP-25) |
| ENT-08 | resume_version | id, candidate_profile_id, template_code, body_text, language_code, version_no | Draft, Active, Archived | User entry | Personal | CONFLICTING | Docket p.2, Sec 2; p.3, Sec 4 | Core Workflow vs Tier 2 (GAP-07) |
| ENT-09 | profile_project | id, owner_profile_id, profile_type, role_name, start_date, end_date, outcome | Active, Completed | User entry | Personal | STATED | Docket p.3, Sec 4; p.6, Sec 7 | Covers candidate and gig projects |
| ENT-10 | assessment_and_course | id, candidate_profile_id, item_type, score_value, enrolled_at, completed_at | Enrolled, Completed | User entry | Personal | CONFLICTING | Docket p.2, Sec 2; p.3, Sec 4 | Core Workflow vs Tier 2 (GAP-07) |
| ENT-11 | organisation | id, legal_name, tax_reg_id, country_code, verification_status, parent_org_id, account_status | Pending, Verified, Rejected, Suspended | User entry | Internal | STATED | Docket p.3, Sec 4; p.5, Sec 6 | Lacks Company culture/Life tab (GAP-26) |
| ENT-12 | recruiter_mapping | id, organisation_id, recruiter_user_id, effective_from, effective_to | Active, Expired | User entry | Internal | STATED | Docket p.6, Sec 7; p.8, B34 | Effective-dated; owned by MOD-05 |
| ENT-13 | job_requirement | id, organisation_id, category_code, positions_count, salary_min, salary_max, currency_code, is_open_to_consultants, publish_state | Draft, Published, Closed | User entry | Public | STATED | Docket p.2, Sec 2; p.3, Sec 4 | 8 job categories |
| ENT-14 | questionnaire | id, job_requirement_id, question_text, question_type, is_required | Active, Archived | User entry | Public | STATED | Docket p.2, Sec 2; p.6, Sec 7 | Attached to job requirements |
| ENT-15 | application | id, job_requirement_id, candidate_profile_id, status_code, applied_at, updated_at | Applied, Shortlisted, Interviewed, Offered, Joined, Rejected | User entry | Personal | STATED | Docket p.3, Sec 4; p.5, Sec 6 | Full-scale target: 100M rows |
| ENT-16 | gig_worker_profile | id, user_account_id, availability_window, service_offering, charge_rate, currency_code | Active, Unavailable, Suspended | User entry | Personal | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Separate from ENT-06 |
| ENT-17 | gig_request | id, organisation_id, start_date, end_date, price_type, price_amount, currency_code, status_code | Open, Assigned, Completed, Closed | User entry | Public | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Primary revenue category |
| ENT-18 | gig_application_assignment | id, gig_request_id, gig_worker_profile_id, handoff_ref, fulfilment_status, earnings_estimated, earnings_total, earnings_projected, currency_code | Applied, Accepted, Rejected, Fulfilled | External system | Internal | STATED | Docket p.2, Sec 2; p.5, Sec 6 | External fulfilment earnings boundary |
| ENT-19 | gig_list_and_rating | id, organisation_id, gig_worker_profile_id, list_type, assignment_id, rating_score | Active | User entry | Internal | STATED | Docket p.2, Sec 2; p.3, Sec 4 | Favourites, blacklists, ratings |
| ENT-20 | licence_and_seat | id, organisation_id, plan_id, max_users, max_devices_per_user, allocated_user_id, seat_status | Active, Revoked, Expired | User entry | Internal | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG9 | Positive-integer checks |
| ENT-21 | device_and_session | id, user_account_id, device_identifier, started_at, last_activity_at, ended_at, revoked_at | Active, Expired, Revoked | User entry | Sensitive | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG9 | Login device limit count |
| ENT-22 | sourcing_and_outreach | id, job_requirement_id, requester_user_id, consultant_user_id, decision_status, outreach_batch_id, candidate_profile_id | Requested, Accepted, Declined, Sent | User entry | Internal | STATED | Docket p.2, Sec 2; p.9, B37 | Consultant requests + bulk outreach |
| ENT-23 | subscription_payment_wallet | id, licence_id, period_start, period_end, payment_order_ref, amount, currency_code, wallet_balance, ledger_entry_type, original_entry_id | Pending, Paid, Refunded, Cancelled | External system | Sensitive | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG10; p.5, Sec 6 | Append-only ledger; no card/bank data |
| ENT-24 | audit_log_and_history | id, actor_user_id, entity_type, entity_id, action_code, credit_deduction, currency_code, occurred_at | Appended | Calculated | Internal | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG4, RG10 | Append-only audit, download & view history |
| ENT-25 | master_data_and_i18n | id, domain_type, code, language_code, display_name, is_active, sort_order | Active, Inactive | Import | Public | STATED | Docket p.3, Sec 4; p.4, Sec 5 RG3, RG7 | Lookups + UI translation keys |
| ENT-26 | notification_and_community | id, user_account_id, channel_code, delivery_status, post_id, reaction_type, ticket_status, faq_key | Queued, Delivered, Failed, Open, Closed | User entry | Personal | STATED | Docket p.3, Sec 4; p.5, Sec 6; p.10, B48 | High-volume delivery write path |
| ENT-27 | analytics_mart | id, dim_key, fact_date, metric_name, metric_value, refreshed_at | Refreshed | Calculated | Internal | STATED | Docket p.4, Sec 5 RG8; p.6, Sec 7; p.10, B49 | Prefixed analytical objects (Sec 8 KPIs GAP-01) |

#### Relationships (F5.3)

| From | Relationship | To | Source |
| --- | --- | --- | --- |
| ENT-01 | One to one | ENT-02 | Docket p.10, B53 |
| ENT-01 | Many to many | ENT-03 | Docket p.8, B27 |
| ENT-01 | One to many | ENT-04 | Docket p.10, B53 |
| ENT-01 | One to one | ENT-06 | Docket p.3, Sec 4 |
| ENT-01 | One to one | ENT-16 | Docket p.2, Sec 2 |
| ENT-06 | One to many | ENT-07 | Docket p.3, Sec 4 |
| ENT-06 | One to many | ENT-08 | Docket p.3, Sec 4 |
| ENT-06 | One to many | ENT-09 | Docket p.3, Sec 4 |
| ENT-06 | One to many | ENT-10 | Docket p.3, Sec 4 |
| ENT-06 | One to many | ENT-05 | Docket p.10, B53 |
| ENT-11 | One to many | ENT-12 | Docket p.8, B28 |
| ENT-11 | One to many | ENT-13 | Docket p.3, Sec 4 |
| ENT-13 | One to many | ENT-14 | Docket p.2, Sec 2 |
| ENT-13 | One to many | ENT-15 | Docket p.3, Sec 4 |
| ENT-06 | One to many | ENT-15 | Docket p.3, Sec 4 |
| ENT-11 | One to many | ENT-17 | Docket p.2, Sec 2 |
| ENT-17 | One to many | ENT-18 | Docket p.8, B29 |
| ENT-16 | One to many | ENT-18 | Docket p.8, B29 |
| ENT-18 | One to one | ENT-19 | Docket p.8, B29 |
| ENT-11 | One to many | ENT-20 | Docket p.3, Sec 4 |
| ENT-01 | One to many | ENT-21 | Docket p.9, B39 |
| ENT-13 | One to many | ENT-22 | Docket p.9, B40 |
| ENT-20 | One to many | ENT-23 | Docket p.9, B41 |
| ENT-01 | One to many | ENT-24 | Docket p.10, B53 |
| ENT-01 | One to many | ENT-26 | Docket p.10, B51 |

## 4. Non-functional requirements

### 4.1 Scalability (N1)

| ID | Sub-parameter | Target and unit | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SCA-01 | N1.1 Total users | 10 million candidate profiles (full scale); 1 million candidate profiles (laptop seed) | Whole system | STATED | Docket p.2, Sec 1; p.5, Sec 6 | Laptop seed used for direct measurement |
| NFR-SCA-02 | N1.2 Peak users | NOT STATED | Whole system | NOT STATED | Docket p.5, Sec 6 | Concurrent user target missing (see GAP-10) |
| NFR-SCA-03 | N1.3 Data volume | 10 million candidate profiles, 1 million job requirements, 100 million applications (full scale); 1 million profiles, 100,000 jobs, 5 million applications (laptop seed) | Whole system | STATED | Docket p.5, Sec 6 | Extrapolation required from laptop scale |
| NFR-SCA-04 | N1.4 Growth | NOT STATED | Whole system | NOT STATED | Docket p.5, Sec 6 | Annual growth % missing (see GAP-11) |
| NFR-SCA-05 | N1.5 Response time | NOT STATED | Whole system | NOT STATED | Docket p.11, B70 | B70 cites missing Section 10 (see GAP-02) |
| NFR-SCA-06 | N1.6 Availability | NOT STATED | Whole system | NOT STATED | Docket p.5, Sec 6 | Monthly uptime % missing (see GAP-12) |

### 4.2 Compliance (N2)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-CMP-01 | N2.1 Law or standard | NOT STATED | Whole system | NOT STATED | Docket p.4, Sec 5 | No named external law or regulation in Docket |
| NFR-CMP-02 | N2.2 Obligation | Comply with Docket Section 5 Rule Groups 1–10 and tag every column with RG6 sensitivity class | Whole system | STATED | Docket p.4, Sec 5 RG1–RG10 | Deviations require written reason and risk |
| NFR-CMP-03 | N2.3 Consent | Store user consent records linked to user accounts; withdrawal mechanism NOT STATED | MOD-04 | STATED | Docket p.3, Sec 4; p.10, B50 | Missing withdrawal process logged in GAP-13 |
| NFR-CMP-04 | N2.4 Data retention | Define retention rules per entity including deletion on request and on inactivity; exact durations NOT STATED | Whole system | STATED | Docket p.4, Sec 5 RG4 | Exact durations missing (see GAP-14) |
| NFR-CMP-05 | N2.5 Data location | NOT STATED | Whole system | NOT STATED | Docket p.4, Sec 5 | Country/region residency missing (see GAP-15) |
| NFR-CMP-06 | N2.6 Audit evidence | Append-only audit trail, rule compliance table, query execution plans, threat model, backup/restore log and Gate 2 sign-off | Whole system | STATED | Docket p.4, Sec 5; p.11, B65–B82 | Panel defence artefacts |

### 4.3 Security (N3)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SEC-01 | N3.1 Sign-in | Password (password hashing required in B78) | MOD-04 | STATED | Docket p.11, B78 | MFA/SSO/OTP not stated (see GAP-16) |
| NFR-SEC-02 | N3.2 Access control | By role | Whole system | STATED | Docket p.2, Sec 3; p.11, B79 | Enforced in DB or access layer plus entity blocking/company/consultant scoping |
| NFR-SEC-03 | N3.3 Encryption | Both | Whole system | INFERRED | Docket p.4, Sec 5 RG6; p.11, B75–B77 | Encryption, tokenisation or masking stated for Sensitive data; transport TLS inferred |
| NFR-SEC-04 | N3.4 Audit log | Record every sensitive action, device/session revocation and licence device-limit breach attempt in append-only log | MOD-04 | STATED | Docket p.2, Sec 3; p.4, Sec 5 RG4, RG9 | Immutable to app users |
| NFR-SEC-05 | N3.5 Threat protection | Produce threat model and controls (access control, audit trail, password hashing, session controls) and execute access-rule isolation tests | Whole system | STATED | Docket p.11, B78–B79 | Penetration testing NOT STATED |
| NFR-SEC-06 | N3.6 Backup and recovery | Backup and restore seeded database and record time against RTO in Section 10 | Whole system | STATED | Docket p.11, B80 | RPO and numeric RTO missing due to missing Sec 10 (see GAP-02) |

### 4.4 User experience (N4)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-UX-01 | N4.1 Devices | NOT STATED | Whole system | NOT STATED | Docket p.2, Sec 1 | UI build is out of scope; target client devices not listed (see GAP-17) |
| NFR-UX-02 | N4.2 Accessibility | NOT STATED | Whole system | NOT STATED | Docket p.2, Sec 1 | WCAG level not stated (see GAP-17) |
| NFR-UX-03 | N4.3 Languages | Multilingual UI data support in UTF-8 using keyed translation table with default language fallback | MOD-01 | STATED | Docket p.2, Sec 1; p.4, Sec 5 RG7 | Specific UI languages list missing (see GAP-18) |
| NFR-UX-04 | N4.4 Ease of use | NOT STATED | Whole system | NOT STATED | Docket p.2, Sec 1 | Task click/second targets missing (see GAP-17) |
| NFR-UX-05 | N4.5 Notifications | Support job alerts and notification delivery status across email, SMS and messaging app | MOD-10 | STATED | Docket p.2, Sec 2; p.5, Sec 6 | Channel-per-event matrix NOT STATED |
| NFR-UX-06 | N4.6 Error help | Log system errors centrally in audit/error logging domain | MOD-04 | STATED | Docket p.3, Sec 4 | User-facing error text NOT STATED (see GAP-19) |

### 4.5 Multi-tenancy (N5)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-MT-01 | N5.1 Tenancy needed | Yes | Whole system | INFERRED | Docket p.2, Sec 3; p.3, Sec 4 | Multiple employer/client organisations with isolated recruiter views |
| NFR-MT-02 | N5.2 Tenant | Employer or client organisation account hierarchy | MOD-05 | INFERRED | Docket p.3, Sec 4; p.6, Sec 7 | Derived from Account and organisation domain |
| NFR-MT-03 | N5.3 Data separation | Shared tables | Whole system | INFERRED | Docket p.4, Sec 5 RG2; p.5, Sec 6 | Single PostgreSQL/MySQL schema logically scoped by organisation/company ID |
| NFR-MT-04 | N5.4 Tenant settings | NOT STATED | Whole system | NOT STATED | Docket p.3, Sec 4 | Per-tenant custom settings missing (see GAP-19) |
| NFR-MT-05 | N5.5 Tenant administrator | Account Admin manages account profile, account status and organisation hierarchy | MOD-05 | STATED | Docket p.2, Sec 3; p.3, Sec 4 | Scoped to owning organisation |
| NFR-MT-06 | N5.6 Tenant limits | Positive-integer maximum users per licence and maximum devices per user | MOD-07 | STATED | Docket p.4, Sec 5 RG9 | Check constraints and login enforcement |

## 5. Links

### Feature links

| Feature | Business requirement it meets | Business rules that control it | Entities it uses |
| --- | --- | --- | --- |
| FEA-01 | BRQ-06 | BR-16 | ENT-25 |
| FEA-02 | BRQ-07 | BR-16 | ENT-25 |
| FEA-03 | BRQ-01 | BR-04, BR-05 | ENT-01, ENT-02 |
| FEA-04 | BRQ-05 | BR-16 | ENT-06, ENT-07 |
| FEA-05 | BRQ-05 | BR-16 | ENT-09 |
| FEA-06 | BRQ-02 | BR-16 | ENT-08 |
| FEA-07 | BRQ-02 | BR-16 | ENT-10 |
| FEA-08 | BRQ-02 | BR-16 | ENT-06 |
| FEA-09 | BRQ-06 | BR-12 | ENT-24 |
| FEA-10 | BRQ-01 | BR-16 | ENT-11 |
| FEA-11 | BRQ-01 | BR-01, BR-05 | ENT-11, ENT-12 |
| FEA-12 | BRQ-01 | BR-01, BR-02, BR-16 | ENT-13 |
| FEA-13 | BRQ-01 | BR-16 | ENT-14 |
| FEA-14 | BRQ-03 | BR-03, BR-05 | ENT-13, ENT-06, ENT-05 |
| FEA-15 | BRQ-01 | BR-01, BR-05 | ENT-15 |
| FEA-16 | BRQ-01 | BR-01 | ENT-15, ENT-06 |
| FEA-17 | BRQ-06 | BR-05 | ENT-01, ENT-03 |
| FEA-18 | BRQ-06 | BR-16 | ENT-04 |
| FEA-19 | BRQ-06 | BR-10 | ENT-24 |
| FEA-20 | BRQ-02 | BR-03, BR-05 | ENT-05 |
| FEA-21 | BRQ-04 | BR-08 | ENT-16 |
| FEA-22 | BRQ-04 | BR-06, BR-07 | ENT-17, ENT-18 |
| FEA-23 | BRQ-04 | BR-07, BR-09 | ENT-18 |
| FEA-24 | BRQ-04 | BR-09 | ENT-19 |
| FEA-25 | BRQ-06 | BR-14 | ENT-20 |
| FEA-26 | BRQ-06 | BR-15, BR-10 | ENT-21, ENT-24 |
| FEA-27 | BRQ-05 | BR-02, BR-05 | ENT-22 |
| FEA-28 | BRQ-01 | BR-03, BR-11 | ENT-22, ENT-23 |
| FEA-29 | BRQ-04 | BR-13 | ENT-23 |
| FEA-30 | BRQ-04 | BR-11 | ENT-23 |
| FEA-31 | BRQ-04 | BR-11 | ENT-23 |
| FEA-32 | BRQ-06 | BR-12, BR-11 | ENT-24, ENT-23 |
| FEA-33 | BRQ-07 | BR-16 | ENT-26 |
| FEA-34 | BRQ-02 | BR-16 | ENT-26 |
| FEA-35 | BRQ-02 | BR-16 | ENT-26 |
| FEA-36 | BRQ-02 | BR-16 | ENT-26 |
| FEA-37 | BRQ-03 | BR-16 | ENT-27 |
| FEA-38 | NONE | NONE | ENT-27 |

### Compliance obligation links

| Obligation | Entities covered |
| --- | --- |
| NFR-CMP-02 | ENT-01, ENT-02, ENT-03, ENT-04, ENT-05, ENT-06, ENT-07, ENT-08, ENT-09, ENT-10, ENT-11, ENT-12, ENT-13, ENT-14, ENT-15, ENT-16, ENT-17, ENT-18, ENT-19, ENT-20, ENT-21, ENT-22, ENT-23, ENT-24, ENT-25, ENT-26, ENT-27 |
| NFR-CMP-03 | ENT-01, ENT-04 |
| NFR-CMP-04 | ENT-01, ENT-06, ENT-07, ENT-08, ENT-15, ENT-16, ENT-24 |
| NFR-CMP-06 | ENT-24, ENT-23, ENT-21, ENT-27 |

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| GAP-01 | CONFLICTING: Docket references Section 8 KPIs (p.6, p.10), but Section 8 is missing from the PDF | MOD-11, FEA-37, ENT-27 | Please supply the missing Section 8 KPI definitions for the analytics layer | Northbridge Workforce Systems | NOT STATED |
| GAP-02 | CONFLICTING: Docket references Section 10 benchmark method and RTO (p.11, B70, B80), but Section 10 is missing from the PDF | NFR-SCA-05, NFR-SEC-06 | Please supply the missing Section 10 latency method, RPO and RTO targets | Northbridge Workforce Systems | NOT STATED |
| GAP-03 | CONFLICTING: Docket p.2 references Section 12 for laptop 10M profile note, but Section 12 is missing from the PDF | Scope (p.2) | Should the Section 12 reference point to Section 6 Environment and Sizing instead? | Northbridge Workforce Systems | NOT STATED |
| GAP-04 | CONFLICTING: Gig marketplace is assigned to Phase 3 on p.6 module table but to Phase 2 (Milestones 7–10) on p.8 | MOD-06 | Is Gig marketplace delivered in Phase 2 or Phase 3? | Team Lead | NOT STATED |
| GAP-05 | CONFLICTING: Phase 3 modules (Licences, Sourcing, Subscriptions) list "Assigned member" on p.6 but assign Member A, B and C on p.9 | MOD-07, MOD-08, MOD-09 | Confirm Member A/B/C ownership for Phase 3 matches p.9 | Team Lead | NOT STATED |
| GAP-06 | CONFLICTING: Master data is listed as Common (Phase 1) on p.6, yet omitted from Phase 1 milestones B4–B23 on p.7 until B60 seeding | MOD-01 | When should Master data entities, relationships, columns and constraints be signed off? | Team Lead | NOT STATED |
| GAP-07 | CONFLICTING: Resumes, self-assessments, blocking lists and support tickets/FAQs are Core Workflows (p.2) yet Tier 2 Expected domains (p.3) | SUB-01, SUB-02, SUB-03, SUB-04, FEA-06, FEA-07, FEA-20, FEA-35 | Confirm whether these four domains are mandatory Tier 1 or optional Tier 2 | Northbridge Workforce Systems | NOT STATED |
| GAP-08 | CONFLICTING: Sessions appear under Administration ("identity only", p.6) and Licences/devices/sessions (p.6, p.9) | MOD-04, MOD-07, ENT-21 | Which module owns the authoritative session table and foreign keys? | Team Lead | NOT STATED |
| GAP-09 | CONFLICTING: B65 specifies "about twelve queries" with plans for "the top ten", while B70 benchmarks top ten | B65, B70 | Which exact ten queries comprise the benchmark set? | Team Lead | NOT STATED |
| GAP-10 | NOT STATED: Peak concurrent users target missing | NFR-SCA-02 | What is the peak concurrent user count at 10 million profiles? | Northbridge Workforce Systems | NOT STATED |
| GAP-11 | NOT STATED: Annual data/user growth rate missing | NFR-SCA-04 | What % annual growth must the physical design accommodate? | Northbridge Workforce Systems | NOT STATED |
| GAP-12 | NOT STATED: Monthly availability % missing | NFR-SCA-06 | What uptime % SLA is required per month? | Northbridge Workforce Systems | NOT STATED |
| GAP-13 | NOT STATED: External law/regulation name and consent withdrawal process missing | NFR-CMP-01, NFR-CMP-03, ENT-04 | Which privacy/labour regulations apply and how is consent withdrawn? | Northbridge Workforce Systems | NOT STATED |
| GAP-14 | NOT STATED: Exact data retention durations per entity missing | NFR-CMP-04 | How many months/years is each entity retained before deletion or anonymisation? | Northbridge Workforce Systems | NOT STATED |
| GAP-15 | NOT STATED: Data residency region/country missing | NFR-CMP-05 | In which country or region must personal and payment data reside? | Northbridge Workforce Systems | NOT STATED |
| GAP-16 | NOT STATED: MFA, SSO and OTP requirements missing | NFR-SEC-01 | Are MFA, SSO or OTP required beyond password authentication? | Northbridge Workforce Systems | NOT STATED |
| GAP-17 | NOT STATED: Client device matrix, WCAG level and ease-of-use thresholds missing | NFR-UX-01, NFR-UX-02, NFR-UX-04 | What devices, accessibility standard and task-time targets apply once UI is built? | Northbridge Workforce Systems | NOT STATED |
| GAP-18 | NOT STATED: Exact list of supported UI languages missing | NFR-UX-03, BRQ-07 | Which UI language codes must be populated in the translation table? | Northbridge Workforce Systems | NOT STATED |
| GAP-19 | NOT STATED: User-facing error copy and per-tenant custom settings missing | NFR-UX-06, NFR-MT-04 | What error guidance standards and tenant-configurable settings apply? | Northbridge Workforce Systems | NOT STATED |
| GAP-20 | NOT STATED: Success measure for legacy consolidation view missing | BRQ-01 | What metric proves legacy records are successfully unified? | Northbridge Workforce Systems | NOT STATED |
| GAP-21 | NOT STATED: Success measure for candidate retention missing | BRQ-02 | What target % retention improvement is expected over legacy channels? | Northbridge Workforce Systems | NOT STATED |
| GAP-22 | NOT STATED: Revenue target for gig marketplace missing | BRQ-04 | What target share or amount defines success for gig as primary revenue? | Northbridge Workforce Systems | NOT STATED |
| GAP-23 | NOT STATED (competitor gap): Structured IT skill versions, years used and last used (Naukri parity) missing from Docket | FEA-04, ENT-07 | Should candidate skills capture version, years used and last used year? | Product Owner | NOT STATED |
| GAP-24 | NOT STATED (competitor gap): Expected salary and notice period preference fields (Naukri/Monster parity) missing from Docket | FEA-04, ENT-07 | Should candidate career preferences include expected salary and notice period? | Product Owner | NOT STATED |
| GAP-25 | NOT STATED (competitor gap): Peer skill endorsements and written recommendations (LinkedIn parity) missing from Docket | FEA-04, ENT-07 | Are peer endorsements and written recommendations in scope for Talentra? | Product Owner | NOT STATED |
| GAP-26 | NOT STATED (competitor gap): Company culture / Life tab and employee advocacy (LinkedIn parity) missing from Docket | FEA-10, ENT-11 | Should employer profiles support culture/Life content and employee advocacy? | Product Owner | NOT STATED |
| GAP-27 | NOT STATED (competitor gap): Confidential / anonymous resume mode (Monster parity) only partially covered by blocking/privacy settings | FEA-20, ENT-06 | Should candidates have an anonymous/confidential visibility toggle masking identity? | Product Owner | NOT STATED |
| GAP-28 | Missing link (NONE) for FEA-38 optional Tier 3 coverage; competitor veteran/diversity filters (Monster parity) also NOT STATED | FEA-38, FEA-14 | Should optional Tier 3 snapshots link to formal BRQ/BR rows, and are diversity/veteran filters in scope? | Product Owner | NOT STATED |

## 7. Text left out

| Source | What it covers | Why it was left out |
| --- | --- | --- |
| Docket p.1 | Title cover, confidentiality notice and 2-day hackathon duration / team size 3–5 | Not a product requirement |
| Docket p.2, Sec 1 | Out of scope items: building UI, live external service integration, loading 10M profiles on a laptop, ETL and data migration | Explicitly out of scope for this version |
| Docket p.2, Sec 3 | Employer sub-roles (separate posting, interviewing and pipeline roles) | Explicitly out of scope for this version |
| Docket p.5, Sec 6 | Participant laptop hardware recommendations (16–32 GB RAM, 8 CPU, 512 GB SSD) | Hackathon lab setup, not a Talentra product requirement |
| Docket p.12 | Closing motivational note ("Good luck") | Not a requirement |

## 8. Words and short forms

| Term | Meaning in this project |
| --- | --- |
| TPO | Placement Officer role supporting campus and fresher hiring |
| Gig | Short-duration, project-based work with a defined window, fixed or rate-based price, one-way bidding and external fulfilment handoff |
| Resdex | Naukri.com's recruiter resume database search product (competitor_research_notes.md Sec 1) |
| RG1–RG10 | Mandatory Data Standards and Domain Rules groups in Docket Section 5 |
| RG6 | Sensitive data classification: Public, Internal, Personal, Sensitive |
| E.164 | Standard international phone number format with country code |
| UTF-8 | Character encoding required end to end for all text and multilingual UI strings |
| RTO | Recovery Time Objective referenced in missing Docket Section 10 |
| RPO | Recovery Point Objective (hours of data that may be lost) |
| OSG | Output Schema Graph, the structured requirement template used in this document |
| NOT STATED | Value not present in attached source documents; tracked in Section 6 |
| CONFLICTING | Attached source disagrees with itself or omits a referenced section; tracked in Section 6 |
| INFERRED | Item derived from source evidence or competitor notes with reason stated in Note |

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-12-31 | First version | 211 items added (Q1–Q12), 28 gaps logged (Q23) | Stage 1 Phase 3 Feature Discovery Prompt 2 trial run 2 on exact unchanged reference OSG | Gemini Helium (Medium), mentor_p3_trial_2 |