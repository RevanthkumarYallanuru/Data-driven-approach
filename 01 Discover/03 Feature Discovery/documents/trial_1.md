# Feature discovery: Talentra

## 1. Document details

| Detail | Value |
| --- | --- |
| Project | Talentra (Job Search and Demand Management Platform) |
| Source document | Talentra-Database-Design-Hackathon-Docket.pdf (12 pages, version NOT STATED, date NOT STATED); competitor_research_notes.md (2026-12-31) |
| OSG version used | Dec 29, 2026 (mentor reference OSG, unchanged) |
| Prepared by | Gemini Helium (Medium), mentor_p3_trial_1 |
| Reviewed by | NOT REVIEWED |
| Document version | 1.0 |

## 2. Requirement in numbers

Talentra is a job search and demand management platform designed by Northbridge Workforce Systems to unify legacy hiring systems across permanent, staffing, campus, gig, and consultant-sourced work at a target scale of 10 million candidate profiles. It serves candidates, gig workers, employers, recruiters, freelance consultants, placement officers (TPO), guests, and administrators. The biggest gap is that Sections 8, 10, and 12 referenced inside the Docket are missing from the PDF, leaving KPIs, response-time targets, availability, RTO/RPO, and full-scale laptop constraints unspecified alongside internal priority and module-ownership conflicts.

| ID | Count | Number |
| --- | --- | --- |
| Q1 | Modules | 12 |
| Q2 | Sub-modules | 6 |
| Q3 | Features | 46 |
| Q4 | Functional requirements | 46 |
| Q5 | Stakeholders | 10 |
| Q6 | Actors | 12 |
| Q7 | Roles | 9 |
| Q8 | Workflows | 12 |
| Q9 | Business requirements | 8 |
| Q10 | Business rules | 22 |
| Q11 | Data entities | 38 |
| Q12 | Non-functional requirements (Q13 to Q17 added) | 19 |
| Q13 | Scalability requirements | 2 |
| Q14 | Compliance requirements | 3 |
| Q15 | Security requirements | 6 |
| Q16 | User experience requirements | 3 |
| Q17 | Multi-tenancy requirements | 5 |
| Q18 | Laws and standards | 0 |
| Q19 | Total items (Q1 to Q12 added) | 240 |
| Q20 | Items STATED | 216 |
| Q21 | Items INFERRED | 13 |
| Q22 | Items CONFLICTING | 11 |
| Q23 | Open gaps | 26 |

## 3. Functional requirements

### 3.1 Modules and features (F1)

#### Modules and sub-modules (F1.1, F1.2)

| ID | Name | Belongs to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| MOD-01 | Master data | Whole system | STATED | Docket p.6 | Common module (Phase 1); Team-owned. |
| MOD-02 | Profile | Whole system | STATED | Docket p.6 | Common module (Phase 1); Team-owned. |
| MOD-03 | Jobs and Applications | Whole system | STATED | Docket p.6 | Common module (Phase 1); Team-owned. |
| MOD-04 | Administration | Whole system | STATED | Docket p.6, p.8, p.10 | Individual module (Phase 2, Member A); overlaps with Phase 4 shared team items (see GAP-14). |
| MOD-05 | Organisation and account | Whole system | STATED | Docket p.6, p.8 | Individual module (Phase 2, Member B). |
| MOD-06 | Gig marketplace | Whole system | STATED | Docket p.6, p.8 | Individual module; listed as Phase 3 on p.6 but Phase 2 on p.8 (see GAP-13). |
| MOD-07 | Licences, seats, devices and sessions | Whole system | STATED | Docket p.6, p.9 | Individual module (Phase 3, Member A on p.9; "Assigned member" on p.6). |
| MOD-08 | Sourcing and consultant requests | Whole system | STATED | Docket p.6, p.9 | Individual module (Phase 3, Member B on p.9; "Assigned member" on p.6). |
| MOD-09 | Subscriptions, wallet, payments and download history | Whole system | STATED | Docket p.6, p.9 | Individual module (Phase 3, Member C on p.9; "Assigned member" on p.6). |
| MOD-10 | Notifications, preferences and community | Whole system | STATED | Docket p.6, p.10 | Individual module; listed as Phase 3 on p.6 but Phase 4 Team on p.10 (see GAP-13). |
| MOD-11 | Analytics layer and reporting marts | Whole system | STATED | Docket p.6, p.10 | Individual module; listed as Phase 3 on p.6 but Phase 4 Team on p.10 (see GAP-13). |
| MOD-12 | Optional Tier 3 stretch coverage | Whole system | STATED | Docket p.3, p.6 | Optional, unassigned: salary benchmarks, company ratings, trending jobs, dashboard aggregates, feature flags. |
| SUB-01 | Candidate profile core | MOD-02 | INFERRED | Docket p.3, p.6 | Logical grouping of identity/contact, education, experience, skills, languages, projects, and completion score. |
| SUB-02 | Candidate engagement and readiness | MOD-02 | INFERRED | Docket p.3, p.6 | Logical grouping of resume versions, assessments, course enrolments, activity log, views, bookmarks, and referrals. |
| SUB-03 | Gig worker profile and lists | MOD-06 | INFERRED | Docket p.2, p.3, p.6 | Logical grouping of separate gig worker profiles, availability, rates, favourites, and blacklists. |
| SUB-04 | Gig lifecycle and external reconciliation | MOD-06 | INFERRED | Docket p.2, p.3, p.6 | Logical grouping of gig requests, applications, assignments, handoff references, earnings references, and ratings. |
| SUB-05 | Subscriptions and payment orders | MOD-09 | INFERRED | Docket p.3, p.6 | Logical grouping of plans, periods, renewals, cancellations, entitlements, orders, invoices, and refunds. |
| SUB-06 | Wallet ledger and download history | MOD-09 | INFERRED | Docket p.3, p.6 | Logical grouping of wallet balances, append-only ledger, credit consumption, and profile download history. |

#### Features (F1.3)

| ID | Feature | Module | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| FEA-01 | Reference master data management | MOD-01 | STATED | Docket p.3, p.6 | Cities, states, countries, skills, qualifications, industries, job roles, employment/work types, languages, enumeration lookup codes. Tier 1. |
| FEA-02 | Multilingual UI translation keys | MOD-01 | STATED | Docket p.4 RG7, p.6 | Key-based UI string table with per-language translations and default-language fallback; exceeds Naukri/Monster/LinkedIn data standard (INFERRED, competitor_research_notes.md Sec 4). |
| FEA-03 | Candidate registration and authentication | MOD-02 | STATED | Docket p.2, p.3 | Candidate self-registration and login. Core workflow; Tier 1. |
| FEA-04 | Candidate profile core management | SUB-01 | STATED | Docket p.2, p.3 | Personal, contact, education, work experience, skills, languages. Tier 1. Competitor parity: Naukri/Monster/LinkedIn capture these plus Resume Headline, About/Summary, IT skill versions, expected salary, notice period (INFERRED, competitor_research_notes.md Sec 1–4). |
| FEA-05 | Candidate and gig project portfolio | SUB-01 | STATED | Docket p.3 | Projects with role, duration, and outcome. Tier 1. Parity with Naukri Employment & Project Details (INFERRED, competitor_research_notes.md Sec 1). |
| FEA-06 | Profile completion scoring | SUB-01 | STATED | Docket p.3, p.6 | Tier 2 domain; supports retention objective. |
| FEA-07 | Candidate activity logging | SUB-02 | STATED | Docket p.3, p.6 | Login, profile update, and resume download events. Tier 2. |
| FEA-08 | Resume creation, versions, and templates | SUB-02 | CONFLICTING | Docket p.2, p.3 | Listed in Core Workflows (p.2) but placed in Tier 2 (p.3); see GAP-15. Parity with Naukri Resume Maker and Monster AI Resume Builder (INFERRED, competitor_research_notes.md Sec 1–2). |
| FEA-09 | Candidate self-assessment and scores | SUB-02 | CONFLICTING | Docket p.2, p.3 | Self-assessment is in Core Workflows (p.2), but assessments and scores are Tier 2 (p.3); see GAP-15. |
| FEA-10 | Course enrolment tracking | SUB-02 | STATED | Docket p.3, p.6 | Tier 2 domain. |
| FEA-11 | Profile view history tracking | SUB-02 | STATED | Docket p.3, p.6 | Tracks which employers/recruiters viewed a candidate profile and when. Tier 2. Parity with Naukri analytics / LinkedIn visibility (INFERRED, competitor_research_notes.md Sec 1, 3). |
| FEA-12 | Employer and recruiter shortlist/bookmark history | SUB-02 | STATED | Docket p.3, p.6 | Tier 2. Parity with LinkedIn Talent Pipeline folders (INFERRED, competitor_research_notes.md Sec 3). |
| FEA-13 | Referral tracking | SUB-02 | STATED | Docket p.3, p.6 | Tracked under Profile on p.6 and referral events under Notifications on p.6/p.10 (see GAP-14). Tier 2. |
| FEA-14 | Job requirement posting and lifecycle | MOD-03 | STATED | Docket p.2, p.3, p.6 | Posting, status, positions, requirements, publish state, consultant openness across 8 job categories. Tier 1. Parity with Naukri/Monster+/LinkedIn job posting consoles (INFERRED, competitor_research_notes.md Sec 1–3). |
| FEA-15 | Job requirement questionnaires | MOD-03 | STATED | Docket p.2, p.6 | Screening questionnaires attached to job requirements. Core workflow; Tier 1. Parity with Naukri custom screening & LinkedIn knock-out questions (INFERRED, competitor_research_notes.md Sec 1, 3). |
| FEA-16 | Job search and discovery | MOD-03 | STATED | Docket p.2, p.3, p.6 | Candidate job search across categories and locations. Core workflow; Tier 1. |
| FEA-17 | Job application and pipeline tracking | MOD-03 | STATED | Docket p.2, p.3, p.6 | Applied, shortlisted, interviewed, offered, joined, rejected. Tier 1. Exceeds basic Naukri Response Manager tags (INFERRED, competitor_research_notes.md Sec 1). |
| FEA-18 | Candidate job search and application history | MOD-03 | STATED | Docket p.3, p.6 | Tier 2 domain. |
| FEA-19 | User, role, permission, and consent administration | MOD-04 | STATED | Docket p.2, p.3, p.6, p.8 | Users, credentials, roles, permissions, identity sessions, consent records. Tier 1. |
| FEA-20 | Entity blocking lists | MOD-04 | CONFLICTING | Docket p.2, p.3, p.6 | Listed in Core Workflows and mandatory rule (p.2) but placed in Tier 2 (p.3); see GAP-15. Exceeds all 3 competitors via hard DB-enforced invisibility (INFERRED, competitor_research_notes.md Sec 4). |
| FEA-21 | Append-only audit trail and error logging | MOD-04 | STATED | Docket p.2, p.3, p.4 RG4 | Immutable audit trail of sensitive actions and system error logging. Tier 1. |
| FEA-22 | Employer and client organisation onboarding | MOD-05 | STATED | Docket p.2, p.3, p.6 | Company details, locations, tax/registration identifiers, verification status. Tier 1. Partial parity with LinkedIn Company Pages; lacks Life/culture tab (INFERRED, competitor_research_notes.md Sec 3–4). |
| FEA-23 | Organisation hierarchy and account administration | MOD-05 | STATED | Docket p.3, p.6, p.8 | Account profiles, account admins, account status, hierarchy. Tier 1. |
| FEA-24 | Effective-dated recruiter-to-organisation mapping | MOD-05 | STATED | Docket p.3, p.6, p.8 | Maps recruiters to owning organisations with effective dates. Tier 1. |
| FEA-25 | Gig worker profile management | SUB-03 | STATED | Docket p.2, p.3, p.6 | Separate profile from permanent/temp candidates with availability, service offerings, charge rates. Tier 1. Exceeds all 3 competitors (INFERRED, competitor_research_notes.md Sec 4). |
| FEA-26 | Gig worker favourites and blacklists | SUB-03 | STATED | Docket p.2, p.3, p.6 | Requesters maintain favourite and blacklisted gig workers. Tier 1. Exceeds all 3 competitors (INFERRED, competitor_research_notes.md Sec 4). |
| FEA-27 | Gig request creation with windows and pricing | SUB-04 | STATED | Docket p.2, p.3, p.6 | Short-duration project requests with start/end window and fixed or rate-based price. Tier 1. Exceeds all 3 competitors (INFERRED, competitor_research_notes.md Sec 4). |
| FEA-28 | One-way gig application and accept/reject | SUB-04 | STATED | Docket p.2, p.3, p.6 | Gig workers apply; bids do not flow both ways; requester accepts/rejects; non-overlapping windows. Tier 1. |
| FEA-29 | External gig fulfilment handoff and earnings reference | SUB-04 | STATED | Docket p.2, p.3, p.5 | Stores handoff reference, status reconciliation, and external earnings (estimated, total, projected). Tier 1. |
| FEA-30 | Completed gig ratings | SUB-04 | STATED | Docket p.2, p.3, p.6 | Requesters rate completed gigs. Tier 1. |
| FEA-31 | Subscription licence and seat allocation | MOD-07 | STATED | Docket p.3, p.4 RG9, p.6, p.9 | Max users/licence, max devices/user, seat allocation. Tier 1. Exceeds Naukri multi-user quota basics (INFERRED, competitor_research_notes.md Sec 1, 4). |
| FEA-32 | Device registration, active sessions, and login limits | MOD-07 | STATED | Docket p.3, p.4 RG9, p.9 | Device registration, login attempts, active session tracking, login-time device limit enforcement, auditable revocation. Tier 1. Exceeds all 3 competitors (INFERRED, competitor_research_notes.md Sec 4). |
| FEA-33 | Consultant sourcing request and accept/decline | MOD-08 | STATED | Docket p.2, p.3, p.6, p.9 | Freelance consultants request to source on consultant-open jobs; employer accepts or declines. Tier 1. Exceeds all 3 competitors (INFERRED, competitor_research_notes.md Sec 4). |
| FEA-34 | Candidate sourcing, shortlists, and bulk outreach | MOD-08 | STATED | Docket p.2, p.6, p.9 | Sourcing shortlists, bulk outreach batches and recipients. Core workflow; Tier 1. Parity with Naukri Resdex bulk outreach and Monster drip campaigns (INFERRED, competitor_research_notes.md Sec 1–2). |
| FEA-35 | Subscription plans, renewals, and entitlements | SUB-05 | STATED | Docket p.3, p.4 RG10, p.6, p.9 | Plans, non-overlapping periods, renewals, cancellations, entitlements. Tier 1. |
| FEA-36 | Payment orders, invoices, and refunds | SUB-05 | STATED | Docket p.3, p.5, p.6, p.9 | External payment gateway references, status, invoices, refunds; no raw card/bank data. Tier 1. |
| FEA-37 | Wallet recharge, append-only ledger, and credit consumption | SUB-06 | STATED | Docket p.2, p.3, p.4 RG10, p.6 | Recharge, credits consumed for postings, profile downloads, and outreach; immutable ledger. Tier 1. Exceeds competitors on immutable ledger integrity (INFERRED, competitor_research_notes.md Sec 4). |
| FEA-38 | Profile download history | SUB-06 | STATED | Docket p.3, p.4 RG10, p.6 | Append-only record of who downloaded which candidate profile, when, and credit deduction. Tier 1. |
| FEA-39 | Support tickets and FAQs | MOD-10 | CONFLICTING | Docket p.2, p.3, p.6 | Listed in Core Workflows (p.2) but placed in Tier 2 (p.3); see GAP-15. |
| FEA-40 | Notification preferences, job alerts, and delivery status | MOD-10 | STATED | Docket p.2, p.3, p.5, p.6 | Alert/language/privacy preferences and delivery logs (email, SMS, messaging app). Tier 1. Parity with Monster candidate alerts (INFERRED, competitor_research_notes.md Sec 2). |
| FEA-41 | Community posts and reactions | MOD-10 | STATED | Docket p.3, p.6, p.10 | Tier 2 domain. |
| FEA-42 | Analytics star schema and KPI reporting marts | MOD-11 | STATED | Docket p.6, p.10 | Dimensions, facts, SCD keys, and aggregates for KPIs in missing Section 8 (see GAP-01). |
| FEA-43 | Salary benchmarks | MOD-12 | STATED | Docket p.3, p.5, p.6 | Optional Tier 3 stretch; reference-only external data with source and refresh date. |
| FEA-44 | Company ratings | MOD-12 | STATED | Docket p.3, p.5, p.6 | Optional Tier 3 stretch; reference-only external data with source and refresh date. |
| FEA-45 | Trending job snapshots and dashboard aggregates | MOD-12 | STATED | Docket p.3, p.6 | Optional Tier 3 stretch coverage. |
| FEA-46 | Feature flags | MOD-12 | STATED | Docket p.3, p.6 | Optional Tier 3 stretch coverage. |

#### Functional requirements (F1.4, F1.5, F1.6)

| ID | Feature | The system shall | Priority | Acceptance criterion | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-01 | FEA-01 | Store cities, states, countries, skills, qualifications, industries, job roles, employment types, work types, languages, and all enumeration lookup codes with active flag and sort order. | Must | Zero free-text enumeration columns exist; every lookup row carries code, active flag, and sort order. | STATED | Docket p.3, p.4 RG3, p.6 | RG3 mandatory rule. |
| FR-02 | FEA-02 | Store UI labels as keys with per-language translations in UTF-8 and define fallback to the default language. | Must | Every UI key resolves to a translation or falls back to the default language without exposing raw keys. | STATED | Docket p.4 RG3, RG7 | Multilingual UI data support. |
| FR-03 | FEA-03 | Allow candidates to register accounts and authenticate using hashed credentials stored separately. | Must | Unique lowercase email constraint prevents duplicates; plaintext passwords are never stored. | STATED | Docket p.2, p.4 RG3, p.11 B78 | Core workflow. |
| FR-04 | FEA-04 | Store candidate personal, contact, education, work experience, skills, and language records. | Must | Phone numbers use E.164 with separate country field; personal fields carry RG6 Personal classification. | STATED | Docket p.3, p.4 RG3, RG6 | Tier 1. |
| FR-05 | FEA-05 | Store candidate and gig projects with role, duration, and outcome. | Must | Project end date is validated not earlier than start date via DB check constraint. | STATED | Docket p.3, p.4 RG2 | Tier 1. |
| FR-06 | FEA-06 | Compute and store a profile completion score for candidates. | Should | Score is stored as fixed-precision decimal within a defined range. | STATED | Docket p.3, p.4 RG3 | Tier 2. |
| FR-07 | FEA-07 | Log candidate login, profile update, and resume download events. | Should | Each event records actor, timestamp in UTC, and event type. | STATED | Docket p.3, p.4 RG3 | Tier 2. |
| FR-08 | FEA-08 | Store multiple resume versions and templates linked to candidate profiles. | Should | Each candidate can create and retrieve versioned resumes linked to a template reference. | CONFLICTING | Docket p.2, p.3 | Core p.2 vs Tier 2 p.3; see GAP-15. |
| FR-09 | FEA-09 | Store candidate self-assessments and resulting scores. | Should | Assessment score links to candidate and timestamp with range check constraint. | CONFLICTING | Docket p.2, p.3 | Core p.2 vs Tier 2 p.3; see GAP-15. |
| FR-10 | FEA-10 | Store candidate course enrolments and completion status. | Should | Enrolment links candidate to course record with status lookup code. | STATED | Docket p.3 | Tier 2. |
| FR-11 | FEA-11 | Record employer or recruiter views of candidate profiles as append-only rows. | Should | Every profile view inserts an immutable row with viewer, candidate, and UTC timestamp. | STATED | Docket p.3, p.4 RG10 | Tier 2. |
| FR-12 | FEA-12 | Store employer and recruiter shortlist and bookmark history for candidates. | Should | Bookmark records preserve actor, candidate, and timestamp without overwriting prior history. | STATED | Docket p.3, p.6 | Tier 2. |
| FR-13 | FEA-13 | Track candidate referrals and referral events. | Should | Referral record links referrer, referee, target job (if applicable), and UTC timestamp. | STATED | Docket p.3, p.6, p.10 | Tier 2. |
| FR-14 | FEA-14 | Support creating, publishing, updating, and closing job requirements across all 8 in-scope categories with consultant-openness flag. | Must | Min salary never exceeds max salary; status and category reference lookup tables; consultant-open flag is NOT NULL. | STATED | Docket p.2, p.3, p.4 RG2–RG3 | Tier 1. |
| FR-15 | FEA-15 | Attach screening questionnaires to job requirements. | Must | Every questionnaire references a valid job_requirement_id via enforced foreign key. | STATED | Docket p.2, p.6 | Tier 1. |
| FR-16 | FEA-16 | Support searching published job requirements by role, location, category, and employment type. | Must | Search queries execute cleanly at 100,000 jobs laptop seed with measured execution plans. | STATED | Docket p.2, p.5, p.11 | Tier 1. |
| FR-17 | FEA-17 | Track applications through applied, shortlisted, interviewed, offered, joined, and rejected stages. | Must | Every stage transition validates against status lookup codes and preserves history. | STATED | Docket p.2, p.3, p.6 | Tier 1. |
| FR-18 | FEA-18 | Maintain candidate job search history and past application history. | Should | Candidate can query past searches and applications ordered by UTC timestamp. | STATED | Docket p.3, p.6 | Tier 2. |
| FR-19 | FEA-19 | Manage users, credentials, roles, permissions, identity sessions, and consent records with DB-enforced RBAC. | Must | Unauthorized read/write attempts outside a role fail at DB or access layer in B79 tests. | STATED | Docket p.2, p.3, p.11 B79 | Tier 1. |
| FR-20 | FEA-20 | Allow candidates to block employers, recruiters, or consultants and hide blocked candidates from those parties. | Must | A blocked party receives zero rows for the blocking candidate in all DB visibility queries. | CONFLICTING | Docket p.2, p.3, p.10 | Mandatory rule p.2 vs Tier 2 p.3; see GAP-15. |
| FR-21 | FEA-21 | Record every sensitive action in an append-only audit trail and capture system errors separately. | Must | Application database role cannot UPDATE or DELETE audit trail rows. | STATED | Docket p.2, p.3, p.4 RG4 | Tier 1. |
| FR-22 | FEA-22 | Store employer and client organisations, locations, tax/registration IDs, and verification status. | Must | Tax/registration IDs store country and type code; verification outcome references external check. | STATED | Docket p.2, p.3, p.4 RG3, p.5 | Tier 1. |
| FR-23 | FEA-23 | Store account profiles, account admins, account status, and organisation hierarchy. | Must | Hierarchy supports parent-child linkage without violating referential integrity. | STATED | Docket p.3, p.6, p.8 | Tier 1. |
| FR-24 | FEA-24 | Maintain effective-dated mappings between recruiters and their owning employer organisation. | Must | Recruiter visibility is restricted strictly to jobs assigned to their currently mapped organisation. | STATED | Docket p.2, p.3, p.6, p.8 | Tier 1. |
| FR-25 | FEA-25 | Maintain gig worker profiles separate from permanent/temp candidate profiles with availability, offerings, and rates. | Must | Rates store fixed-precision decimal plus companion currency code. | STATED | Docket p.2, p.3, p.4 RG3 | Tier 1. |
| FR-26 | FEA-26 | Allow requesters to maintain favourite and blacklisted gig workers. | Must | A blacklisted gig worker cannot be duplicated in active assignment for the same requester. | STATED | Docket p.2, p.3, p.6 | Tier 1. |
| FR-27 | FEA-27 | Store gig requests with start/end window and defined fixed or rate-based price. | Must | Check constraint enforces end_time >= start_time; price stores fixed-precision decimal and currency. | STATED | Docket p.2, p.3, p.4 RG2–RG3 | Tier 1. |
| FR-28 | FEA-28 | Allow gig workers to apply to gig requests one-way and prevent overlapping gig windows per worker. | Must | Reverse requester-to-worker bidding is disallowed; overlapping gig assignment insert is rejected by DB constraint/locking. | STATED | Docket p.2, p.8 B35 | Tier 1. |
| FR-29 | FEA-29 | Store external fulfilment handoff reference, reconciled status, and external earnings figures. | Must | No fulfilment workflow executes locally; estimated/total/projected earnings reference external system ID. | STATED | Docket p.2, p.3, p.5 | Tier 1. |
| FR-30 | FEA-30 | Allow requesters to rate completed gigs. | Must | Rating is permitted only after assignment status reaches completed. | STATED | Docket p.2, p.3, p.6 | Tier 1. |
| FR-31 | FEA-31 | Store subscription licences with positive-integer max users and max devices per user and track seat allocation. | Must | Check constraints require max_users > 0 and max_devices_per_user > 0; concurrency enforced by DB. | STATED | Docket p.3, p.4 RG2, RG9 | Tier 1. |
| FR-32 | FEA-32 | Register devices, track sessions, enforce device limit at login, and audit revocations and limit-exceed attempts. | Must | Active sessions never exceed max_devices_per_user under concurrent logins; expired/revoked sessions excluded. | STATED | Docket p.3, p.4 RG9, p.9 B45 | Tier 1. |
| FR-33 | FEA-33 | Allow freelance consultants to submit sourcing requests only on consultant-open job requirements for employer decision. | Must | Sourcing request against a non-open job is rejected at DB/access layer. | STATED | Docket p.2, p.3, p.9 B46 | Tier 1. |
| FR-34 | FEA-34 | Support employer/recruiter candidate sourcing shortlists and bulk outreach batches with per-recipient tracking. | Must | Each outreach batch tracks individual recipient rows, channel, and candidate reference. | STATED | Docket p.2, p.6, p.9 B37 | Tier 1. |
| FR-35 | FEA-35 | Store subscription plans, non-overlapping periods, renewals, cancellations, and entitlements. | Must | Overlapping subscription periods for the same licence are rejected by DB constraint/exclusion rule. | STATED | Docket p.3, p.4 RG10, p.9 B47 | Tier 1. |
| FR-36 | FEA-36 | Store payment orders, gateway status references, invoices, and refunds without raw card or bank data. | Must | Zero card PAN or bank account columns exist in schema; payment gateway reference is unique/idempotent. | STATED | Docket p.3, p.5, p.6 | Tier 1. |
| FR-37 | FEA-37 | Track wallet balances, recharges, and credit consumption in an append-only ledger. | Must | Ledger rows cannot be updated or deleted; corrections insert a compensating row referencing the original. | STATED | Docket p.2, p.3, p.4 RG10 | Tier 1. |
| FR-38 | FEA-38 | Record profile downloads with actor, subject candidate, UTC timestamp, and credit deduction as append-only rows. | Must | Every download creates an immutable history row linked to wallet ledger deduction when applicable. | STATED | Docket p.3, p.4 RG10 | Tier 1. |
| FR-39 | FEA-39 | Support creating/tracking support tickets and maintaining FAQ entries. | Should | Ticket links submitting user, status lookup code, and timestamps; FAQ links category and translations. | CONFLICTING | Docket p.2, p.3, p.6 | Core p.2 vs Tier 2 p.3; see GAP-15. |
| FR-40 | FEA-40 | Store notification, job alert, language, and privacy preferences plus notification delivery statuses. | Must | Delivery log records channel, status, and UTC timestamp; message bodies not stored longer than audit requires. | STATED | Docket p.2, p.3, p.5, p.10 | Tier 1. |
| FR-41 | FEA-41 | Support community posts and user reactions. | Should | Reactions link uniquely to post and actor with reaction type lookup code. | STATED | Docket p.3, p.6, p.10 | Tier 2. |
| FR-42 | FEA-42 | Provide analytical star schema (dimensions, facts, SCD keys, and aggregates) prefixed distinctly from OLTP tables. | Should | All analytical objects follow RG8 naming prefix and defined refresh rules. | STATED | Docket p.4 RG8, p.6, p.10 | Dependent on missing Section 8 KPIs (GAP-01). |
| FR-43 | FEA-43 | Optionally store external salary benchmark references with source attribution and refresh date. | Could | Each benchmark row carries source name and UTC refresh timestamp. | STATED | Docket p.3, p.5, p.6 | Tier 3 optional. |
| FR-44 | FEA-44 | Optionally store external company rating references with source attribution and refresh date. | Could | Each rating row carries source name and UTC refresh timestamp. | STATED | Docket p.3, p.5, p.6 | Tier 3 optional. |
| FR-45 | FEA-45 | Optionally store trending job snapshots and dashboard aggregates. | Could | Snapshot rows carry snapshot timestamp and analytical prefix. | STATED | Docket p.3, p.6 | Tier 3 optional. |
| FR-46 | FEA-46 | Optionally store feature flag definitions and toggle states. | Could | Flag rows carry key, NOT NULL boolean state with default, and audit columns. | STATED | Docket p.3, p.4 RG3, p.6 | Tier 3 optional. |

### 3.2 Roles and actors (F2)

#### Stakeholders (F2.1)

| ID | Stakeholder | Status | Source | Note |
| --- | --- | --- | --- | --- |
| STK-01 | Northbridge Workforce Systems (platform owner & legacy operator) | STATED | Docket p.1, p.2 | Operates legacy systems and sponsors the Talentra redesign. |
| STK-02 | Candidates (permanent, temporary, fresher, apprentice) | STATED | Docket p.2 | Core job-seeking population. |
| STK-03 | Gig workers | STATED | Docket p.2 | Separate worker profile in primary revenue category. |
| STK-04 | Employers and client organisations | STATED | Docket p.2, p.3 | Post requirements, verify accounts, hold licences/wallets. |
| STK-05 | Recruiters (internal and staffing) | STATED | Docket p.2, p.3 | Source candidates for assigned company jobs only. |
| STK-06 | Freelance consultants | STATED | Docket p.2, p.3 | Source candidates on consultant-open jobs. |
| STK-07 | Placement officers (TPO) | STATED | Docket p.2 | Campus and fresher hiring participants. |
| STK-08 | Platform administrators (Super Admin, Admin, Account Admin) | STATED | Docket p.2, p.3 | Govern platform security, accounts, hierarchies, and audit. |
| STK-09 | Hackathon evaluation panel | STATED | Docket p.2, p.5 | Reviews schema justification, benchmarks, integration matrix, and defence. |
| STK-10 | External service operators (payment, verification, fulfilment, messaging) | INFERRED | Docket p.5 | Implied by the 9 external integration boundaries requiring ownership and SLA clarity. |

#### Actors (F2.2, F2.3, F2.6)

| ID | Actor | Actor type | Roles held | Goal | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ACT-01 | Super Admin | Person | ROL-01 | Govern platform-wide access, master data, security, and audit. | STATED | Docket p.2 | Exact privilege matrix NOT STATED (see GAP-17). |
| ACT-02 | Admin | Person | ROL-02 | Administer operational users, verification, support, and moderation. | STATED | Docket p.2 | Exact split vs Super Admin NOT STATED (see GAP-17). |
| ACT-03 | Account Admin | Person | ROL-03 | Manage organisation account profile, hierarchy, licences, and seats. | STATED | Docket p.2, p.3, p.6 | Exact boundary vs Employer NOT STATED (see GAP-17). |
| ACT-04 | Guest | Person | ROL-04 | Browse public job listings and FAQs before registration. | STATED | Docket p.2 | Exact public view boundaries NOT STATED. |
| ACT-05 | Candidate | Person | ROL-05 | Build profile, manage resumes/gig profile, search and apply, block entities. | STATED | Docket p.2 | Covers permanent/temp candidates and gig workers (see GAP-16). |
| ACT-06 | Employer | Person | ROL-06 | Register/verify company, post jobs/gigs, decide consultant requests, manage wallet. | STATED | Docket p.2 | Sub-roles inside employer org explicitly out of scope (p.2). |
| ACT-07 | Recruiter | Person | ROL-07 | Source candidates, run bulk outreach, manage applications for mapped company jobs. | STATED | Docket p.2 | Cannot register candidates on their behalf. |
| ACT-08 | Consultant | Person | ROL-08 | Request sourcing rights on consultant-open jobs and submit shortlists. | STATED | Docket p.2 | Restricted to consultant-open requirements only. |
| ACT-09 | Placement Officer (TPO) | Person | ROL-09 | Coordinate campus and fresher hiring pipelines. | STATED | Docket p.2 | Detailed permissions NOT STATED (see GAP-17). |
| ACT-10 | Payment Gateway | External system | NOT APPLICABLE | Process payment orders, webhooks, refunds, and return transaction references. | STATED | Docket p.5 | External source of truth for card/bank data. |
| ACT-11 | Gig Fulfilment System | External system | NOT APPLICABLE | Execute accepted gig assignments and supply reconciled earnings figures. | STATED | Docket p.2, p.5 | External source of truth for fulfilment & earnings. |
| ACT-12 | Scheduled Retention and Reconciliation Job | Scheduled job | NOT APPLICABLE | Enforce inactivity/deletion retention rules, session expiry, and sync reconciliation. | INFERRED | Docket p.4 RG4, p.5 | Derived from RG4 "scheduled process" and periodic sync requirement. |

#### Roles (F2.4)

| ID | Role | Status | Source | Note |
| --- | --- | --- | --- | --- |
| ROL-01 | Super Admin | STATED | Docket p.2 | Named role; platform-level authority. |
| ROL-02 | Admin | STATED | Docket p.2 | Named role; operational admin. |
| ROL-03 | Account Admin | STATED | Docket p.2, p.3, p.6 | Named role; organisation/account admin. |
| ROL-04 | Guest | STATED | Docket p.2 | Named role; unauthenticated visitor. |
| ROL-05 | Candidate | STATED | Docket p.2 | Named role; permanent/temp/gig applicant. |
| ROL-06 | Employer | STATED | Docket p.2 | Named role; sub-roles explicitly out of scope. |
| ROL-07 | Recruiter | STATED | Docket p.2 | Named role; scoped to mapped company jobs. |
| ROL-08 | Consultant | STATED | Docket p.2 | Named role; scoped to consultant-open jobs. |
| ROL-09 | Placement Officer (TPO) | STATED | Docket p.2 | Named role; campus/fresher scope. |

#### Permissions (F2.5)

| Role | Feature | Permission | Source |
| --- | --- | --- | --- |
| ROL-01 | FEA-01 | View, Create, Edit, Approve, Delete | Docket p.2, p.6 |
| ROL-01 | FEA-02 | View, Create, Edit, Approve, Delete | Docket p.2, p.4 RG7 |
| ROL-01 | FEA-19 | View, Create, Edit, Approve, Delete | Docket p.2, p.6 |
| ROL-01 | FEA-21 | View | Docket p.2, p.4 RG4 (append-only) |
| ROL-01 | FEA-31 | View, Create, Edit, Approve | Docket p.2, p.3, p.4 RG9 |
| ROL-01 | FEA-32 | View, Edit | Docket p.2, p.4 RG9 (revoke) |
| ROL-01 | FEA-42 | View | Docket p.2, p.6 |
| ROL-01 | FEA-46 | View, Create, Edit | Docket p.2, p.3 |
| ROL-02 | FEA-21 | View | Docket p.2, p.4 RG4 |
| ROL-02 | FEA-22 | View, Approve | Docket p.2, p.3 |
| ROL-02 | FEA-39 | View, Edit, Approve | Docket p.2, p.3 |
| ROL-02 | FEA-41 | View, Delete | Docket p.2, p.3 |
| ROL-03 | FEA-23 | View, Edit | Docket p.2, p.3, p.6 |
| ROL-03 | FEA-24 | View, Create, Edit | Docket p.2, p.3, p.6 |
| ROL-03 | FEA-31 | View, Edit | Docket p.2, p.3, p.4 RG9 |
| ROL-03 | FEA-32 | View, Edit | Docket p.2, p.4 RG9 |
| ROL-03 | FEA-35 | View, Create, Edit | Docket p.2, p.3 |
| ROL-04 | FEA-16 | View | Docket p.2 |
| ROL-04 | FEA-39 | View | Docket p.2 (FAQs) |
| ROL-05 | FEA-03 | Create | Docket p.2 |
| ROL-05 | FEA-04 | View, Create, Edit | Docket p.2, p.3 |
| ROL-05 | FEA-05 | View, Create, Edit, Delete | Docket p.2, p.3 |
| ROL-05 | FEA-06 | View | Docket p.3 |
| ROL-05 | FEA-08 | View, Create, Edit, Delete | Docket p.2, p.3 |
| ROL-05 | FEA-09 | View, Create | Docket p.2, p.3 |
| ROL-05 | FEA-10 | View, Create, Edit | Docket p.3 |
| ROL-05 | FEA-16 | View | Docket p.2 |
| ROL-05 | FEA-17 | View, Create | Docket p.2, p.3 |
| ROL-05 | FEA-18 | View | Docket p.3 |
| ROL-05 | FEA-20 | View, Create, Delete | Docket p.2 |
| ROL-05 | FEA-25 | View, Create, Edit | Docket p.2, p.3 |
| ROL-05 | FEA-28 | View, Create | Docket p.2 |
| ROL-05 | FEA-39 | View, Create | Docket p.2 |
| ROL-05 | FEA-40 | View, Create, Edit | Docket p.2, p.3 |
| ROL-05 | FEA-41 | View, Create, Edit | Docket p.3 |
| ROL-06 | FEA-14 | View, Create, Edit | Docket p.2, p.3 |
| ROL-06 | FEA-15 | View, Create, Edit | Docket p.2 |
| ROL-06 | FEA-17 | View, Edit, Approve | Docket p.2, p.3 |
| ROL-06 | FEA-22 | View, Create, Edit | Docket p.2, p.3 |
| ROL-06 | FEA-26 | View, Create, Delete | Docket p.2 |
| ROL-06 | FEA-27 | View, Create, Edit | Docket p.2 |
| ROL-06 | FEA-28 | View, Approve | Docket p.2 |
| ROL-06 | FEA-29 | View | Docket p.2, p.5 |
| ROL-06 | FEA-30 | Create | Docket p.2 |
| ROL-06 | FEA-33 | View, Approve | Docket p.2 |
| ROL-06 | FEA-34 | View, Create | Docket p.2 |
| ROL-06 | FEA-36 | View, Create | Docket p.2, p.3 |
| ROL-06 | FEA-37 | View, Create | Docket p.2, p.3 |
| ROL-06 | FEA-38 | View, Create | Docket p.3 |
| ROL-07 | FEA-11 | View | Docket p.3 |
| ROL-07 | FEA-12 | View, Create, Delete | Docket p.3 |
| ROL-07 | FEA-14 | View, Edit | Docket p.2 (assigned company only) |
| ROL-07 | FEA-17 | View, Edit | Docket p.2, p.3 |
| ROL-07 | FEA-34 | View, Create | Docket p.2 |
| ROL-07 | FEA-38 | View, Create | Docket p.3 |
| ROL-08 | FEA-14 | View | Docket p.2 (open to consultants only) |
| ROL-08 | FEA-33 | View, Create | Docket p.2 |
| ROL-08 | FEA-34 | View, Create | Docket p.2 |
| ROL-09 | FEA-14 | View | Docket p.2 (campus/fresher scope) |
| ROL-09 | FEA-17 | View | Docket p.2 (campus/fresher scope) |

### 3.3 Workflows (F3)

#### Workflows (F3.1, F3.2, F3.6)

| ID | Workflow | Trigger | End state | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01 | Candidate onboarding and profile building | Guest submits registration | Verified candidate account with profile, resume, and self-assessment score | STATED | Docket p.2 | Core workflow. |
| WF-02 | Job search, application, and status tracking | Candidate submits search query | Application progresses through pipeline to final status (joined/rejected) | STATED | Docket p.2 | Core workflow. |
| WF-03 | Employer onboarding, verification, and job posting | Employer initiates registration | Verified organisation with published job requirement | STATED | Docket p.2 | Core workflow. |
| WF-04 | Questionnaire creation attached to job requirement | Employer creates job requirement | Screening questionnaire attached and active on job | STATED | Docket p.2 | Core workflow. |
| WF-05 | Candidate sourcing and bulk outreach | Employer/recruiter searches candidate pool | Shortlist built and bulk outreach batch dispatched with credits deducted | STATED | Docket p.2, p.9 | Core workflow. |
| WF-06 | Consultant sourcing request and approval | Consultant requests to source on open job | Request accepted or declined by employer | STATED | Docket p.2 | Core workflow. |
| WF-07 | Entity blocking by candidate | Candidate selects employer/recruiter/consultant to block | Blocked party cannot see candidate in queries | CONFLICTING | Docket p.2, p.3 | Core mandatory rule p.2 vs Tier 2 p.3; see GAP-15. |
| WF-08 | Wallet recharge and credit consumption | Employer initiates recharge or paid action | Append-only ledger updated and credit balance adjusted | STATED | Docket p.2, p.4 RG10 | Core workflow. |
| WF-09 | Support ticket and FAQ workflow | User submits support ticket or browses FAQ | Ticket resolved or FAQ answered | CONFLICTING | Docket p.2, p.3 | Core workflow p.2 vs Tier 2 p.3; see GAP-15. |
| WF-10 | Notifications and job alert delivery | Alert rule matches or platform event occurs | Notification delivery logged per channel | STATED | Docket p.2, p.5 | Core workflow. |
| WF-11 | Gig request, one-way application, handoff, and rating | Requester posts gig request | Gig fulfilled externally, earnings reconciled, requester submits rating | STATED | Docket p.2, p.5 | Primary revenue category. |
| WF-12 | Subscription, licence seat, and concurrent device login | User initiates login under licensed account | Active session granted within device limit, or rejected and audited | STATED | Docket p.3, p.4 RG9 | Enforces RG9 concurrency rules. |

#### Steps (F3.3, F3.4, F3.5)

| Step | Action | Actor | Feature | Decision | Exception | Source |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01.1 | Register account with unique lowercase email and password | ACT-05 | FEA-03 | Duplicate email? Yes -> reject; No -> create account | Registration fails; log error | Docket p.2, p.4 RG3 |
| WF-01.2 | Record consent and initial login session | ACT-05 | FEA-19 | Consent accepted? Yes -> proceed; No -> block processing | Audit failure recorded | Docket p.2, p.3 |
| WF-01.3 | Populate personal details, education, experience, skills, languages | ACT-05 | FEA-04 | Valid formats (E.164 phone, lookup codes)? Yes -> save | Validation error returned | Docket p.2, p.4 RG3 |
| WF-01.4 | Build or upload versioned resume and complete self-assessment | ACT-05 | FEA-08 | Assessment completed? Yes -> store score; No -> save draft | File/version failure logged | Docket p.2, p.3 |
| WF-02.1 | Search published job requirements | ACT-05 | FEA-16 | Matches found? Yes -> display list; No -> suggest alert | Timeout logged | Docket p.2 |
| WF-02.2 | Submit application with questionnaire answers | ACT-05 | FEA-17 | Already applied or job closed? Yes -> reject; No -> create application | FK/status error logged | Docket p.2, p.3 |
| WF-02.3 | Advance status through shortlisted, interviewed, offered, joined, or rejected | ACT-06 | FEA-17 | Valid next stage? Yes -> update & record history; No -> reject | Invalid transition rejected | Docket p.2, p.3 |
| WF-03.1 | Register employer organisation with tax/registration IDs | ACT-06 | FEA-22 | External check verified? Yes -> mark verified; No -> pending | External service down -> queue retry | Docket p.2, p.5 |
| WF-03.2 | Create and publish job requirement with consultant-openness flag | ACT-06 | FEA-14 | Salary min <= max & verified org? Yes -> publish; No -> hold | Check constraint failure | Docket p.2, p.4 RG2 |
| WF-04.1 | Attach screening questions to job requirement | ACT-06 | FEA-15 | Job exists and owned by org? Yes -> save; No -> deny | Unauthorized access audited | Docket p.2 |
| WF-05.1 | Search unblocked candidate pool | ACT-07 | FEA-34 | Candidate blocked actor? Yes -> exclude silently; No -> show | Query error logged | Docket p.2 |
| WF-05.2 | Download candidate profile and create outreach batch | ACT-07 | FEA-38 | Sufficient credits? Yes -> deduct, log download & dispatch; No -> reject | Insufficient credit rollback | Docket p.2, p.4 RG10 |
| WF-06.1 | Submit sourcing request on consultant-open job | ACT-08 | FEA-33 | Job open to consultants? Yes -> submit pending; No -> reject | Policy violation audited | Docket p.2, p.9 B46 |
| WF-06.2 | Accept or decline consultant sourcing request | ACT-06 | FEA-33 | Accepted? Yes -> grant sourcing scope; No -> close request | Duplicate decision rejected | Docket p.2 |
| WF-07.1 | Candidate adds employer, recruiter, or consultant to block list | ACT-05 | FEA-20 | Valid target entity? Yes -> insert block row; No -> reject | Duplicate block ignored | Docket p.2, p.10 B59 |
| WF-07.2 | Subsequent search/profile query executes for blocked actor | ACT-07 | FEA-20 | Block exists? Yes -> filter out candidate completely; No -> return | Access leak fails B79 test | Docket p.2, p.11 B79 |
| WF-08.1 | Initiate wallet recharge via external payment gateway | ACT-06 | FEA-36 | Payment confirmed? Yes -> append credit ledger row; No -> mark failed | Gateway down -> pending/idempotent retry | Docket p.2, p.5 |
| WF-08.2 | Deduct credits on posting, download, or outreach | ACT-06 | FEA-37 | Balance sufficient? Yes -> append debit row; No -> reject action | Concurrent race locked at DB | Docket p.2, p.4 RG10 |
| WF-09.1 | User submits support ticket referencing issue | ACT-05 | FEA-39 | Valid category? Yes -> open ticket; No -> reject | Submission error logged | Docket p.2 |
| WF-09.2 | Admin resolves ticket or publishes FAQ | ACT-02 | FEA-39 | Resolved? Yes -> close ticket & notify; No -> keep open | Escalation logged | Docket p.2 |
| WF-10.1 | Job alert or system event triggers notification | ACT-12 | FEA-40 | User preference allows channel? Yes -> dispatch; No -> suppress | Provider down -> retry/log status | Docket p.2, p.5 |
| WF-11.1 | Requester posts gig request with window and price | ACT-06 | FEA-27 | End >= start & valid price? Yes -> publish; No -> reject | Check constraint failure | Docket p.2, p.4 RG2 |
| WF-11.2 | Gig worker applies (one-way) to gig request | ACT-05 | FEA-28 | Blacklisted or window overlap? Yes -> reject; No -> record application | Overlap rejected by DB | Docket p.2, p.8 B35 |
| WF-11.3 | Requester accepts application and sends handoff to external fulfilment | ACT-06 | FEA-29 | External handoff accepted? Yes -> store reference; No -> retry | Fulfilment down -> hold handoff | Docket p.2, p.5 |
| WF-11.4 | Reconcile external earnings and submit completion rating | ACT-11 | FEA-30 | Gig marked completed? Yes -> allow rating & sync earnings; No -> block | Duplicate event ignored idempotently | Docket p.2, p.5 |
| WF-12.1 | User submits login credentials with device identifier | ACT-06 | FEA-32 | Active sessions < max_devices_per_user? Yes -> create session; No -> reject & audit | Concurrent login serialized at DB | Docket p.4 RG9, p.9 B45 |
| WF-12.2 | Admin revokes device or session | ACT-03 | FEA-32 | Active session exists? Yes -> mark revoked & audit; No -> return error | Audit write failure rolls back | Docket p.4 RG9 |

### 3.4 Business requirements and rules (F4)

#### Business requirements (F4.1, F4.2)

| ID | Business requirement | Success measure | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| BRQ-01 | Consolidate inconsistent legacy hiring systems into a single unified view of the hiring pipeline. | Single operational and analytical schema supporting all 8 job categories and 11 modules | STATED | Docket p.2, p.6 | Exact migration cutover metrics NOT STATED (see GAP-06). |
| BRQ-02 | Support transactional and analytical workloads at enterprise scale. | 1M candidates / 100k jobs / 5M applications measured on laptop; extrapolated to 10M / 1M / 100M | STATED | Docket p.2, p.5 | Exact latency thresholds missing (Section 10, GAP-02). |
| BRQ-03 | Enable gig and project-based work as the primary revenue category with external fulfilment. | Full gig lifecycle modelled with handoff references and external earnings reconciliation | STATED | Docket p.2, p.5 | Revenue target numbers NOT STATED. |
| BRQ-04 | Improve candidate retention through richer profile engagement and alerts. | Support for resumes, assessments, courses, activity logs, completion score, and alerts | STATED | Docket p.2, p.3 | Retention % target NOT STATED (see GAP-06). |
| BRQ-05 | Enforce security, privacy, licensing, and append-only audit integrity at the database layer. | 100% pass rate on B79 access/audit tests and RG1–RG10 compliance table | STATED | Docket p.2, p.4, p.11 | Mandatory baseline. |
| BRQ-06 | Exceed competitor data coverage across Naukri, Monster, and LinkedIn in priority domains. | Competitive coverage matrix comparing Talentra against all 3 platforms | STATED | Docket p.3 | Reference competitor_research_notes.md Sec 1–4. |
| BRQ-07 | Support multilingual UI data end-to-end without hardcoded strings. | 100% UTF-8 storage and keyed UI translation table with fallback | STATED | Docket p.2, p.4 RG7 | Language list NOT STATED (see GAP-11). |
| BRQ-08 | Monetise hiring activity via subscriptions, licences, wallets, and credit-based downloads/outreach. | Non-overlapping subscription periods, positive licence caps, and append-only wallet ledger | STATED | Docket p.2, p.3, p.4 RG9–RG10 | Pricing amounts NOT STATED. |

#### Business rules (F4.3 to F4.6)

| ID | Business rule | Condition | Outcome | Rule exception | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BR-01 | DB-layer privilege enforcement | Any data read or write | Enforce privileges at database or access layer, not UI only | NONE | STATED | Docket p.2 | Mandatory. |
| BR-02 | Recruiter company scope | Recruiter accesses job requirements | May see and act only on jobs assigned to their own effective-dated company | NONE | STATED | Docket p.2, p.8 B34 | Mandatory. |
| BR-03 | Consultant openness scope | Consultant views or requests to source a job | Allowed only if job requirement is marked open to consultants | NONE | STATED | Docket p.2, p.9 B46 | Mandatory. |
| BR-04 | Candidate blocking invisibility | Candidate blocks employer, recruiter, or consultant | Blocked party must not see that candidate in queries | NONE | STATED | Docket p.2, p.10 B59 | Mandatory. |
| BR-05 | No proxy candidate registration | Recruiter interacts with candidate | Recruiter cannot register candidates on their behalf; may only contact them | NONE | STATED | Docket p.2 | Mandatory. |
| BR-06 | One-way gig bidding | Gig worker applies to gig request | Worker applies; requester accepts/rejects; bids never flow both ways | NONE | STATED | Docket p.2 | Distinct gig rule. |
| BR-07 | Separate gig worker profile | Candidate participates in gig marketplace | Gig worker holds separate profile with availability, offerings, and charge rates | NONE | STATED | Docket p.2 | Distinct gig rule. |
| BR-08 | Non-overlapping gig windows | Gig worker receives assignment | Overlapping start/end windows for same gig worker are rejected | NONE | STATED | Docket p.8 B35 | Enforced in DB. |
| BR-09 | External gig fulfilment boundary | Gig application accepted | Fulfilment executes externally; platform stores handoff ref and reconciles status | NONE | STATED | Docket p.2, p.5 | Mandatory. |
| BR-10 | External gig earnings boundary | Earnings figures reported | Estimated, total, and projected earnings sourced externally | NONE | STATED | Docket p.2 | Integration boundary. |
| BR-11 | Completed gig rating gate | Requester submits rating | Allowed only for completed gigs | NONE | STATED | Docket p.2 | Distinct gig rule. |
| BR-12 | Naming conventions (RG1) | Creating any DB object | snake_case, singular table names, PK id, FK table_id, no reserved keywords | Documented deviation | STATED | Docket p.4 RG1 | Compliance check required. |
| BR-13 | Keys and constraints (RG2) | Defining tables and columns | Surrogate PK, unique natural keys, enforced FKs, check constraints, DB concurrency locking | Documented deviation | STATED | Docket p.4 RG2 | Compliance check required. |
| BR-14 | Standard domains (RG3) | Defining column types | UTF-8 text limits, lowercase email, E.164 phone, decimal money + currency, UTC timestamps, lookup enumerations | Documented deviation | STATED | Docket p.4 RG3 | Compliance check required. |
| BR-15 | Audit and lifecycle (RG4) | Any business table or audit table | created_at/by, updated_at/by, soft/hard delete rule, retention rule, append-only audit trail | Documented deviation | STATED | Docket p.4 RG4 | Compliance check required. |
| BR-16 | Nullability and unknown values (RG5) | Any nullable column | Written justification required; no sentinel values (0, "NA", "") for missing | Documented deviation | STATED | Docket p.4 RG5 | Compliance check required. |
| BR-17 | Sensitive data classification (RG6) | Every column in data dictionary | Tagged Public, Internal, Personal, or Sensitive | NONE | STATED | Docket p.4 RG6 | Mandatory classification. |
| BR-18 | Multilingual text storage (RG7) | Storing UI labels or user content | UI strings keyed per language with fallback; user content stored once with language recorded | NONE | STATED | Docket p.4 RG7 | Mandatory standard. |
| BR-19 | Positive licence and device limits (RG9) | Licence creation or user login | max_users > 0, max_devices_per_user > 0; active sessions capped at limit; revoke/exceed audited | NONE | STATED | Docket p.4 RG9 | Expired/revoked sessions excluded. |
| BR-20 | Append-only financial and history ledgers (RG10) | Payment, wallet, download, or view event | Append-only rows; corrections insert compensating row referencing original | NONE | STATED | Docket p.4 RG10 | Never UPDATE/DELETE. |
| BR-21 | Non-overlapping subscription periods (RG10) | Creating/renewing subscription | Subscription periods must not overlap for the same licence | NONE | STATED | Docket p.4 RG10 | Enforced by DB constraint/exclusion. |
| BR-22 | No employer sub-roles in v1 | Employer account setup | Separate posting, interviewing, and pipeline sub-roles are explicitly out of scope | Extension path must be documented | STATED | Docket p.2 | Scope boundary. |

### 3.5 Data entities (F5)

#### Entities (F5.1, F5.2, F5.4, F5.5, F5.6)

| ID | Entity | Key attributes | Stages | Data source | Sensitivity | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ENT-01 | user_account | id, email, status, created_at, updated_at | Active, Suspended, Closed | User entry | Personal | STATED | Docket p.3, p.6, p.8 | Core identity record. |
| ENT-02 | user_credential | id, user_account_id, password_hash, updated_at | Active, Rotated | User entry | Sensitive | STATED | Docket p.3, p.4 RG6, p.10 | Unique constraint; hashed. |
| ENT-03 | role | id, code, name_key, active_flag | Active, Inactive | User entry | Internal | STATED | Docket p.2, p.6, p.8 | 9 roles defined. |
| ENT-04 | permission | id, code, feature_ref, action_code | Active, Inactive | User entry | Internal | STATED | Docket p.6, p.8 | Mapped to roles. |
| ENT-05 | consent_record | id, user_account_id, consent_type, granted_at, withdrawn_at | Granted, Withdrawn | User entry | Personal | STATED | Docket p.3, p.6, p.10 | Purpose/withdrawal detail GAP-09. |
| ENT-06 | blocking_entry | id, blocker_id, blocked_party_id, blocked_type, created_at | Active, Removed | User entry | Personal | STATED | Docket p.2, p.3, p.10 | Enforces invisibility rule. |
| ENT-07 | audit_event | id, actor_id, action_code, entity_name, entity_id, occurred_at | Append-only | Calculated | Internal | STATED | Docket p.2, p.4 RG4, p.10 | Immutable. |
| ENT-08 | system_error_log | id, module_code, severity, error_detail, occurred_at | Append-only | Calculated | Internal | STATED | Docket p.3 | Tier 1 domain. |
| ENT-09 | reference_lookup | id, domain_code, code, display_name_key, active_flag, sort_order | Active, Inactive | User entry | Public | STATED | Docket p.3, p.4 RG3, p.6 | Cities, states, countries, skills, qualifications, industries, roles, types. |
| ENT-10 | ui_translation | id, label_key, language_code, translated_text | Active, Inactive | User entry | Public | STATED | Docket p.4 RG7, p.6 | Fallback to default language. |
| ENT-11 | candidate_profile | id, user_account_id, full_name, phone_e164, country_code, location_id, completion_score | Draft, Active, Inactive | User entry | Personal | STATED | Docket p.3, p.4 RG3, p.6 | Competitor gaps (headline, expected salary, notice period) in GAP-21/22. |
| ENT-12 | candidate_education | id, candidate_profile_id, qualification_id, institution, start_date, end_date | Active | User entry | Personal | STATED | Docket p.3, p.6 | Date range check constraint. |
| ENT-13 | candidate_experience | id, candidate_profile_id, employer_name, title, start_date, end_date | Active | User entry | Personal | STATED | Docket p.3, p.6 | Date range check constraint. |
| ENT-14 | candidate_skill | id, candidate_profile_id, skill_id, language_code | Active | User entry | Personal | STATED | Docket p.3, p.6 | IT skill version/last-used gap (GAP-21). |
| ENT-15 | profile_project | id, owner_type, owner_id, title, role_name, start_date, end_date, outcome | Active | User entry | Personal | STATED | Docket p.3 | Covers both candidate and gig projects. |
| ENT-16 | resume_version | id, candidate_profile_id, template_id, version_no, content_ref, created_at | Draft, Active, Archived | User entry | Personal | STATED | Docket p.2, p.3, p.6 | Tier 2 vs Core conflict (GAP-15). |
| ENT-17 | assessment_score | id, candidate_profile_id, assessment_code, score_value, completed_at | Completed | Calculated | Personal | STATED | Docket p.2, p.3, p.6 | Tier 2 vs Core conflict (GAP-15). |
| ENT-18 | course_enrolment | id, candidate_profile_id, course_code, status_code, enrolled_at | Enrolled, Completed, Dropped | User entry | Personal | STATED | Docket p.3, p.6 | Tier 2. |
| ENT-19 | profile_view_event | id, viewer_id, candidate_profile_id, viewed_at | Append-only | Calculated | Personal | STATED | Docket p.3, p.4 RG10 | Tier 2. |
| ENT-20 | candidate_activity_log | id, candidate_profile_id, event_type, occurred_at | Append-only | Calculated | Personal | STATED | Docket p.3 | Tier 2. |
| ENT-21 | organisation | id, parent_org_id, name, tax_id, tax_country_code, verification_status | Pending, Verified, Rejected | User entry | Sensitive | STATED | Docket p.2, p.3, p.4 RG6, p.8 | Tax/registration IDs Sensitive. |
| ENT-22 | organisation_location | id, organisation_id, city_id, address_text, latitude, longitude | Active, Inactive | User entry | Internal | STATED | Docket p.3, p.4 RG3, p.5 | Coordinates optional. |
| ENT-23 | recruiter_mapping | id, recruiter_user_id, organisation_id, effective_from, effective_to | Active, Ended | User entry | Internal | STATED | Docket p.3, p.6, p.8 B34 | Effective-dated mapping. |
| ENT-24 | job_requirement | id, organisation_id, category_code, title, positions, min_salary, max_salary, currency_code, is_open_to_consultants, publish_state | Draft, Published, Closed | User entry | Internal | STATED | Docket p.2, p.3, p.4 RG3 | 8 job categories. |
| ENT-25 | questionnaire | id, job_requirement_id, title, question_set_ref, created_at | Active, Archived | User entry | Internal | STATED | Docket p.2, p.6 | Attached to job requirement. |
| ENT-26 | job_application | id, job_requirement_id, candidate_profile_id, status_code, applied_at | Applied, Shortlisted, Interviewed, Offered, Joined, Rejected | User entry | Personal | STATED | Docket p.2, p.3, p.6 | 5M laptop / 100M full-scale. |
| ENT-27 | gig_worker_profile | id, user_account_id, availability_status, service_offerings, charge_rate, currency_code | Active, Unavailable | User entry | Personal | STATED | Docket p.2, p.3, p.8 | Separate from permanent/temp profile. |
| ENT-28 | gig_request | id, organisation_id, title, start_at, end_at, pricing_type, price_amount, currency_code | Open, Assigned, Completed, Closed | User entry | Internal | STATED | Docket p.2, p.3, p.8 | Non-zero/positive window check. |
| ENT-29 | gig_application | id, gig_request_id, gig_worker_profile_id, status_code, applied_at | Applied, Accepted, Rejected | User entry | Personal | STATED | Docket p.2, p.3, p.8 | One-way only. |
| ENT-30 | gig_assignment | id, gig_request_id, gig_worker_profile_id, handoff_ref, fulfilment_status, external_earnings_est, external_earnings_total, external_earnings_proj, currency_code, rating_score | Assigned, InProgress, Completed | External system | Internal | STATED | Docket p.2, p.5, p.8 | Non-overlapping windows; external earnings. |
| ENT-31 | gig_worker_list | id, organisation_id, gig_worker_profile_id, list_type_code, created_at | Favourite, Blacklisted | User entry | Internal | STATED | Docket p.2, p.3, p.6 | Favourites & blacklists. |
| ENT-32 | subscription_licence | id, organisation_id, plan_code, max_users, max_devices_per_user, period_start, period_end, status_code | Active, Renewed, Cancelled, Expired | User entry | Internal | STATED | Docket p.3, p.4 RG9–RG10, p.9 | Non-overlapping periods. |
| ENT-33 | registered_device_session | id, user_account_id, device_id, login_at, last_activity_at, ended_at, revoke_reason | Active, Expired, Revoked | Calculated | Personal | STATED | Docket p.3, p.4 RG9, p.9 | Counts active sessions vs device limit. |
| ENT-34 | sourcing_request | id, job_requirement_id, consultant_user_id, decision_code, decided_at | Pending, Accepted, Declined | User entry | Internal | STATED | Docket p.2, p.3, p.9 | Job must be consultant-open. |
| ENT-35 | outreach_batch_recipient | id, batch_id, actor_id, candidate_profile_id, channel_code, sent_at, status_code | Queued, Sent, Failed | User entry | Personal | STATED | Docket p.2, p.9 B37 | Bulk outreach tracking. |
| ENT-36 | payment_order_invoice | id, organisation_id, subscription_licence_id, gateway_ref, amount, currency_code, status_code, refund_ref | Created, Paid, Failed, Refunded | External system | Sensitive | STATED | Docket p.3, p.5, p.9 | No raw card/bank data. |
| ENT-37 | wallet_ledger_entry | id, organisation_id, entry_type, amount, currency_code, ref_entry_id, occurred_at | Append-only | Calculated | Sensitive | STATED | Docket p.2, p.3, p.4 RG10, p.9 | Corrections reference original. |
| ENT-38 | profile_download_event | id, actor_id, candidate_profile_id, wallet_ledger_entry_id, downloaded_at | Append-only | Calculated | Personal | STATED | Docket p.3, p.4 RG10, p.9 | Linked to credit deduction. |

#### Relationships (F5.3)

| From | Relationship | To | Source |
| --- | --- | --- | --- |
| ENT-01 | One to one | ENT-02 | Docket p.10 B53 |
| ENT-01 | Many to many | ENT-03 | Docket p.8 B27 |
| ENT-03 | Many to many | ENT-04 | Docket p.8 B27 |
| ENT-01 | One to many | ENT-05 | Docket p.10 B53 |
| ENT-01 | One to many | ENT-06 | Docket p.10 B53 |
| ENT-01 | One to many | ENT-07 | Docket p.10 B53 |
| ENT-01 | One to one | ENT-11 | Docket p.6 |
| ENT-11 | One to many | ENT-12 | Docket p.3, p.6 |
| ENT-11 | One to many | ENT-13 | Docket p.3, p.6 |
| ENT-11 | Many to many | ENT-09 | Docket p.3, p.6 |
| ENT-11 | One to many | ENT-14 | Docket p.3, p.6 |
| ENT-11 | One to many | ENT-15 | Docket p.3, p.6 |
| ENT-11 | One to many | ENT-16 | Docket p.3, p.6 |
| ENT-11 | One to many | ENT-17 | Docket p.3, p.6 |
| ENT-11 | One to many | ENT-18 | Docket p.3, p.6 |
| ENT-11 | One to many | ENT-19 | Docket p.3 |
| ENT-11 | One to many | ENT-20 | Docket p.3 |
| ENT-21 | One to many | ENT-21 | Docket p.8 B28 (hierarchy) |
| ENT-21 | One to many | ENT-22 | Docket p.3, p.8 |
| ENT-21 | One to many | ENT-23 | Docket p.8 B28 |
| ENT-21 | One to many | ENT-24 | Docket p.2, p.3 |
| ENT-24 | One to many | ENT-25 | Docket p.2, p.6 |
| ENT-24 | One to many | ENT-26 | Docket p.2, p.3 |
| ENT-11 | One to many | ENT-26 | Docket p.2, p.3 |
| ENT-01 | One to one | ENT-27 | Docket p.2, p.8 |
| ENT-21 | One to many | ENT-28 | Docket p.2, p.8 |
| ENT-28 | One to many | ENT-29 | Docket p.2, p.8 |
| ENT-27 | One to many | ENT-29 | Docket p.2, p.8 |
| ENT-28 | One to one | ENT-30 | Docket p.2, p.8 B29 |
| ENT-27 | One to many | ENT-30 | Docket p.2, p.8 B29 |
| ENT-21 | One to many | ENT-31 | Docket p.2, p.3 |
| ENT-21 | One to many | ENT-32 | Docket p.3, p.9 |
| ENT-01 | One to many | ENT-33 | Docket p.9 B39 |
| ENT-24 | One to many | ENT-34 | Docket p.9 B40 |
| ENT-11 | One to many | ENT-35 | Docket p.9 B40 |
| ENT-32 | One to many | ENT-36 | Docket p.9 B41 |
| ENT-21 | One to many | ENT-37 | Docket p.3, p.9 B41 |
| ENT-11 | One to many | ENT-38 | Docket p.3, p.9 |
| ENT-37 | One to one | ENT-38 | Docket p.4 RG10 |

## 4. Non-functional requirements

### 4.1 Scalability (N1)

| ID | Sub-parameter | Target and unit | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SCA-01 | N1.1 Total users | 10 million candidate profiles (full scale); 1 million candidate profiles (laptop seed) | Whole system | STATED | Docket p.2, p.5 | Non-candidate user totals NOT STATED (see GAP-05). |
| NFR-SCA-02 | N1.2 Peak users | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-04. |
| NFR-SCA-03 | N1.3 Data volume | Laptop: 1M candidate profiles, 100,000 job requirements, 5M applications; Full: 10M candidate profiles, 1M job requirements, 100M applications | Whole system | STATED | Docket p.5 | Extrapolation required; Section 12 missing (see GAP-03). |
| NFR-SCA-04 | N1.4 Growth | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-04. |
| NFR-SCA-05 | N1.5 Response time | NOT STATED | Whole system | NOT STATED | Docket p.11 B70 | B70 references Section 10, which is missing (see GAP-02). |
| NFR-SCA-06 | N1.6 Availability | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-04. |

### 4.2 Compliance (N2)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-CMP-01 | N2.1 Law or standard | NOT STATED | Whole system | NOT STATED | Docket (absent) | No jurisdiction or privacy law named (see GAP-07). |
| NFR-CMP-02 | N2.2 Obligation | PII protection (encryption, tokenisation, or masking), RG1–RG10 schema standards compliance, and retention handling on request and inactivity | Whole system | STATED | Docket p.4 RG4–RG6, p.11 B75–B77 | Internal docket standard. |
| NFR-CMP-03 | N2.3 Consent | Store consent records linked to user accounts in Administration / shared team items | MOD-04 | STATED | Docket p.3, p.6, p.10 B50 | Purpose and withdrawal workflow NOT STATED (see GAP-09). |
| NFR-CMP-04 | N2.4 Data retention | NOT STATED | Whole system | NOT STATED | Docket p.4 RG4 | Exact duration per entity left to participant (see GAP-08). |
| NFR-CMP-05 | N2.5 Data location | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-07. |
| NFR-CMP-06 | N2.6 Audit evidence | Append-only audit trail, RG1–RG10 compliance table, query execution plans, B79 access/audit test results, backup/restore log | Whole system | STATED | Docket p.2, p.4, p.11 B65, B79–B80 | Panel review deliverables. |

### 4.3 Security (N3)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SEC-01 | N3.1 Sign-in | Password (hashed; MFA, SSO, and one-time code NOT STATED) | Whole system | STATED | Docket p.11 B78 | See GAP-10 for MFA/SSO. |
| NFR-SEC-02 | N3.2 Access control | Both (role-based enforcement plus scope/attribute rules for company mapping, consultant openness, and entity blocking) | Whole system | STATED | Docket p.2, p.11 B78–B79 | Enforced in DB or access layer. |
| NFR-SEC-03 | N3.3 Encryption | Encryption, tokenisation, or masking for Sensitive class columns, contact details, national/tax IDs, payment references, and credentials (transit vs rest choice NOT STATED) | Whole system | STATED | Docket p.4 RG6, p.11 B75–B77 | See GAP-10 for TLS/at-rest spec. |
| NFR-SEC-04 | N3.4 Audit log | Append-only record of every sensitive action, device/session revocations, and device-limit exceed attempts | Whole system | STATED | Docket p.2, p.4 RG4, RG9 | Immutable to app users. |
| NFR-SEC-05 | N3.5 Threat protection | Schema threat model and controls covering RBAC, audit trail, password hashing, and session controls | Whole system | STATED | Docket p.11 B78 | Specific attack/test suite beyond B79 NOT STATED. |
| NFR-SEC-06 | N3.6 Backup and recovery | Backup and restore test measured against RTO referenced in missing Section 10; RPO NOT STATED | Whole system | CONFLICTING | Docket p.11 B80 | Section 10 missing from Docket (see GAP-02). |

### 4.4 User experience (N4)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-UX-01 | N4.1 Devices | Web, Mobile, Tablet (implied by multi-device registration and per-user device limits) | Whole system | INFERRED | Docket p.3, p.4 RG9 | Exact client channels not named; UI is out of scope (p.2). |
| NFR-UX-02 | N4.2 Accessibility | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-12. |
| NFR-UX-03 | N4.3 Languages | Multilingual UI data via UTF-8 keyed translation table with default-language fallback | Whole system | INFERRED | Docket p.2, p.4 RG7 | Specific language list NOT STATED (see GAP-11). |
| NFR-UX-04 | N4.4 Ease of use | NOT STATED | Whole system | NOT STATED | Docket (absent) | UI build out of scope (p.2); see GAP-12. |
| NFR-UX-05 | N4.5 Notifications | Notifications, job alerts, and delivery status across email, SMS, and messaging app providers | MOD-10 | STATED | Docket p.2, p.5 | Message body retention limited to audit need. |
| NFR-UX-06 | N4.6 Error help | NOT STATED | Whole system | NOT STATED | Docket (absent) | Backend error log exists; UI error text out of scope (see GAP-12). |

### 4.5 Multi-tenancy (N5)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-MT-01 | N5.1 Tenancy needed | Yes | Whole system | INFERRED | Docket p.2, p.3, p.6 | Derived from employer/client organisations, account hierarchy, and recruiter scoping. |
| NFR-MT-02 | N5.2 Tenant | Employer or client organisation / Account hierarchy | Whole system | INFERRED | Docket p.3, p.6, p.8 | Owns jobs, wallets, licences, and mapped recruiters. |
| NFR-MT-03 | N5.3 Data separation | NOT STATED | Whole system | NOT STATED | Docket (absent) | Physical isolation model (shared tables vs separate schemas/DBs) NOT STATED (see GAP-18). |
| NFR-MT-04 | N5.4 Tenant settings | Notification preferences, language preference, privacy settings, consultant openness, recruiter mapping | Whole system | INFERRED | Docket p.2, p.3, p.6 | Per-organisation configurable state. |
| NFR-MT-05 | N5.5 Tenant administrator | Account Admin manages account profile, status, hierarchy, and seat allocation; sub-roles inside employer org explicitly out of scope | MOD-05 | STATED | Docket p.2, p.3, p.6 | Extension path required in design. |
| NFR-MT-06 | N5.6 Tenant limits | Positive-integer max users per licence and max devices per user; active session count capped at device limit | MOD-07 | STATED | Docket p.3, p.4 RG9 | Concurrency enforced at DB layer. |

## 5. Links

| Feature | Business requirement it meets | Business rules that control it | Entities it uses |
| --- | --- | --- | --- |
| FEA-01 | BRQ-01, BRQ-07 | BR-12, BR-13, BR-14 | ENT-09 |
| FEA-02 | BRQ-07 | BR-14, BR-18 | ENT-10 |
| FEA-03 | BRQ-04, BRQ-05 | BR-01, BR-05, BR-14, BR-17 | ENT-01, ENT-02, ENT-05 |
| FEA-04 | BRQ-04, BRQ-06 | BR-14, BR-16, BR-17 | ENT-11, ENT-12, ENT-13, ENT-14 |
| FEA-05 | BRQ-04, BRQ-06 | BR-13, BR-14 | ENT-15 |
| FEA-06 | BRQ-04 | BR-14 | ENT-11 |
| FEA-07 | BRQ-04, BRQ-05 | BR-15 | ENT-20 |
| FEA-08 | BRQ-04, BRQ-06 | BR-15, BR-17 | ENT-16 |
| FEA-09 | BRQ-04 | BR-13, BR-14 | ENT-17 |
| FEA-10 | BRQ-04 | BR-13, BR-15 | ENT-18 |
| FEA-11 | BRQ-04, BRQ-05 | BR-20 | ENT-19 |
| FEA-12 | BRQ-01 | BR-02, BR-15 | ENT-11, ENT-26 |
| FEA-13 | BRQ-04 | BR-15 | ENT-01, ENT-11, ENT-24 |
| FEA-14 | BRQ-01, BRQ-02 | BR-02, BR-03, BR-13, BR-14 | ENT-24 |
| FEA-15 | BRQ-01 | BR-13, BR-15 | ENT-24, ENT-25 |
| FEA-16 | BRQ-01, BRQ-02 | BR-12, BR-14 | ENT-09, ENT-24 |
| FEA-17 | BRQ-01, BRQ-02 | BR-01, BR-02, BR-13 | ENT-11, ENT-24, ENT-26 |
| FEA-18 | BRQ-04 | BR-15 | ENT-11, ENT-26 |
| FEA-19 | BRQ-05 | BR-01, BR-15, BR-17 | ENT-01, ENT-02, ENT-03, ENT-04, ENT-05 |
| FEA-20 | BRQ-05 | BR-01, BR-04 | ENT-06, ENT-11 |
| FEA-21 | BRQ-05 | BR-15, BR-20 | ENT-07, ENT-08 |
| FEA-22 | BRQ-01, BRQ-05 | BR-14, BR-17, BR-22 | ENT-21, ENT-22 |
| FEA-23 | BRQ-01, BRQ-05 | BR-13, BR-22 | ENT-21 |
| FEA-24 | BRQ-05 | BR-02, BR-13 | ENT-21, ENT-23 |
| FEA-25 | BRQ-03, BRQ-06 | BR-07, BR-14 | ENT-27 |
| FEA-26 | BRQ-03 | BR-07, BR-13 | ENT-27, ENT-31 |
| FEA-27 | BRQ-03 | BR-06, BR-13, BR-14 | ENT-28 |
| FEA-28 | BRQ-03 | BR-06, BR-08 | ENT-28, ENT-29, ENT-30 |
| FEA-29 | BRQ-03 | BR-09, BR-10 | ENT-30 |
| FEA-30 | BRQ-03 | BR-11 | ENT-30 |
| FEA-31 | BRQ-05, BRQ-08 | BR-13, BR-19 | ENT-32 |
| FEA-32 | BRQ-05, BRQ-08 | BR-19, BR-20 | ENT-32, ENT-33 |
| FEA-33 | BRQ-01, BRQ-06 | BR-03, BR-13 | ENT-24, ENT-34 |
| FEA-34 | BRQ-01, BRQ-08 | BR-02, BR-04, BR-05 | ENT-11, ENT-26, ENT-35 |
| FEA-35 | BRQ-08 | BR-20, BR-21 | ENT-32 |
| FEA-36 | BRQ-08 | BR-17, BR-20 | ENT-32, ENT-36 |
| FEA-37 | BRQ-08 | BR-14, BR-20 | ENT-37 |
| FEA-38 | BRQ-05, BRQ-08 | BR-20 | ENT-11, ENT-37, ENT-38 |
| FEA-39 | BRQ-04 | BR-14, BR-15 | ENT-01, ENT-09 |
| FEA-40 | BRQ-04 | BR-14, BR-18 | ENT-01, ENT-09, ENT-10 |
| FEA-41 | BRQ-04 | BR-15 | ENT-01 |
| FEA-42 | BRQ-01, BRQ-02 | BR-12 | ENT-24, ENT-26, ENT-30, ENT-37 |
| FEA-43 | BRQ-06 | BR-14 | ENT-09 |
| FEA-44 | BRQ-06 | BR-14 | ENT-21 |
| FEA-45 | BRQ-02 | BR-12 | ENT-24 |
| FEA-46 | BRQ-01 | BR-14 | ENT-09 |

| Obligation | Entities covered |
| --- | --- |
| NFR-CMP-02 | ENT-01, ENT-02, ENT-05, ENT-06, ENT-11, ENT-12, ENT-13, ENT-14, ENT-15, ENT-16, ENT-21, ENT-27, ENT-36, ENT-37 |
| NFR-CMP-03 | ENT-01, ENT-05 |
| NFR-CMP-06 | ENT-07, ENT-08, ENT-19, ENT-33, ENT-37, ENT-38 |

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| GAP-01 | CONFLICTING: Docket p.6 & p.10 reference KPIs in Section 8, but Section 8 is missing from the PDF. | FEA-42, MOD-11 | What are the official KPI definitions and target metrics for the analytics star schema? | Northbridge / Hackathon Organisers | NOT STATED |
| GAP-02 | CONFLICTING: Docket p.11 B70 & B80 reference latency benchmarks and RTO in Section 10, but Section 10 is missing from the PDF. | NFR-SCA-05, NFR-SEC-06 | What are the target p50/p95/p99 query latencies, RTO, and RPO? | Northbridge / Hackathon Organisers | NOT STATED |
| GAP-03 | CONFLICTING: Docket p.2 references Section 12 regarding loading 10M profiles on a laptop, but Section 12 is missing from the PDF. | NFR-SCA-03 | What exact constraint or guidance did Section 12 specify for full-scale testing? | Northbridge / Hackathon Organisers | NOT STATED |
| GAP-04 | NOT STATED: Peak concurrent users, annual data growth %, and monthly availability % SLA are missing. | NFR-SCA-02, NFR-SCA-04, NFR-SCA-06 | What peak concurrency, growth rate, and availability target should Talentra design for? | Northbridge / Product Owner | NOT STATED |
| GAP-05 | NOT STATED: Non-candidate user volume targets (employers, recruiters, consultants, TPOs, admins) are missing. | NFR-SCA-01 | What are the expected counts of employer orgs, recruiters, consultants, TPOs, and gig workers? | Northbridge / Product Owner | NOT STATED |
| GAP-06 | NOT STATED: Baseline and target candidate retention % and legacy migration cutover metrics are missing. | BRQ-01, BRQ-04 | What retention uplift or migration completeness targets define business success? | Northbridge / Product Owner | NOT STATED |
| GAP-07 | NOT STATED: Applicable data privacy law, regulation, jurisdiction, and data residency country/region are missing. | NFR-CMP-01, NFR-CMP-05, Q18 | Which legal jurisdiction and privacy regulations govern Talentra data storage and transfers? | Northbridge / Legal | NOT STATED |
| GAP-08 | NOT STATED: Per-entity data retention periods (inactivity and deletion-on-request timelines) are not defined. | NFR-CMP-04 | How many months/years must each entity be retained before anonymisation or deletion? | Northbridge / Legal | NOT STATED |
| GAP-09 | NOT STATED: Consent purpose taxonomy and withdrawal workflow mechanics are missing. | NFR-CMP-03, ENT-05 | What distinct consent purposes exist, and what happens operationally when a user withdraws consent? | Northbridge / Legal | NOT STATED |
| GAP-10 | NOT STATED: MFA/SSO/OTP requirements and explicit TLS/encryption-at-rest standards are missing. | NFR-SEC-01, NFR-SEC-03 | Are MFA, SSO, or OTP required, and what encryption standard applies in transit and at rest? | Northbridge / Security | NOT STATED |
| GAP-11 | NOT STATED: Supported UI language list and default fallback language are missing. | NFR-UX-03, FEA-02 | Which exact languages must Talentra support at launch and which is the default fallback? | Northbridge / Product Owner | NOT STATED |
| GAP-12 | NOT STATED: Accessibility standard (WCAG), task ease-of-use targets, and UI error message guidelines are missing. | NFR-UX-02, NFR-UX-04, NFR-UX-06 | What accessibility level and UX standards apply once UI development starts? | Northbridge / Product Owner | NOT STATED |
| GAP-13 | CONFLICTING: Gig marketplace, Notifications, and Analytics appear as Phase 3 on p.6 but as Phase 2 (Gig) and Phase 4 Team (Notifications/Analytics) on p.8 & p.10. | MOD-06, MOD-10, MOD-11 | Which delivery phase and member ownership table is authoritative? | Northbridge / Hackathon Organisers | NOT STATED |
| GAP-14 | CONFLICTING: Shared team items (credentials, consent, sessions, audit, blocking) overlap between Administration (p.6/p.8) and Phase 4 Team (p.10); referral tracking sits in both Profile and Notifications (p.6). | MOD-04, MOD-02, MOD-10, FEA-13 | Which single module owns each overlapping entity? | Design Team / Organisers | NOT STATED |
| GAP-15 | CONFLICTING: Resume creation, self-assessment, blocking lists, and support tickets/FAQs are Core Workflows on p.2 but Tier 2 ("should/optional") on p.3. | FEA-08, FEA-09, FEA-20, FEA-39, WF-07, WF-09 | Are these mandatory Tier 1 features or optional Tier 2 features? | Northbridge / Product Owner | NOT STATED |
| GAP-16 | NOT STATED: Whether a gig worker uses a separate login role or shares the Candidate role is ambiguous. | ACT-05, ROL-05, ENT-27 | Is Gig Worker a distinct RBAC role or a profile extension under the Candidate role? | Northbridge / Product Owner | NOT STATED |
| GAP-17 | NOT STATED: Fine-grained permission boundaries between Super Admin vs Admin, Account Admin vs Employer, and full TPO permissions are missing. | ROL-01, ROL-02, ROL-03, ROL-09 | What exact CRUD/approve rights distinguish each administrative and TPO role? | Northbridge / Security | NOT STATED |
| GAP-18 | NOT STATED: Physical multi-tenancy isolation strategy (shared tables vs separate schemas vs separate DBs) is left unspecified. | NFR-MT-03 | Should organisations share tables with org_id scoping or use separate schemas/databases? | Design Team | NOT STATED |
| GAP-19 | NOT STATED: DB engine choice (PostgreSQL vs MySQL) is intentionally left open for Milestone 1 decision B1. | Whole system | Which DB engine will the team fix and defend (especially for exclusion constraints & JSON/partitioning)? | Design Team | NOT STATED |
| GAP-20 | NOT STATED: Whether gig requests/applications share the core job/application tables or sit in a separate subsystem is left open. | MOD-03, MOD-06, ENT-24, ENT-28 | Will gigs unify with job_requirement/job_application or run in a separate subsystem? | Design Team | NOT STATED |
| GAP-21 | NOT STATED: Competitor coverage gap — Naukri captures structured IT skill versions, years used, and last used; Talentra Docket only specifies general skills (competitor_research_notes.md Sec 1, 4). | FEA-04, ENT-14 | Should Talentra add version, years_used, and last_used attributes to candidate_skill? | Product / Design Team | NOT STATED |
| GAP-22 | NOT STATED: Competitor coverage gap — Naukri and Monster capture expected salary, notice period, and resume headline (competitor_research_notes.md Sec 1, 2, 4). | FEA-04, ENT-11 | Should Talentra explicitly model resume_headline, expected_salary (+ currency), and notice_period? | Product / Design Team | NOT STATED |
| GAP-23 | NOT STATED: Competitor coverage gap — LinkedIn captures peer skill endorsements and written recommendations (competitor_research_notes.md Sec 3, 4). | FEA-04, ENT-14 | Should Talentra add endorsements and recommendations to match/exceed LinkedIn? | Product / Design Team | NOT STATED |
| GAP-24 | NOT STATED: Competitor coverage gap — LinkedIn provides a Company Page Life/culture tab and employee advocacy metrics (competitor_research_notes.md Sec 3, 4). | FEA-22, ENT-21 | Should Talentra extend organisation profiles with culture/life content and follower metrics? | Product / Design Team | NOT STATED |
| GAP-25 | NOT STATED: Competitor coverage gap — Monster supports confidential/anonymous resume visibility mode beyond binary blocking (competitor_research_notes.md Sec 2, 4). | FEA-20, FEA-40 | Should privacy settings include a confidential/anonymous candidate mode in addition to entity blocking? | Product / Design Team | NOT STATED |
| GAP-26 | NOT STATED: Competitor coverage gap — Monster supports veteran status / diversity filters in resume search (competitor_research_notes.md Sec 2, 4). | FEA-04, FEA-16 | Are optional diversity/veteran filter fields in scope under applicable privacy laws? | Northbridge / Legal | NOT STATED |

## 7. Text left out

| Source | What it covers | Why it was left out |
| --- | --- | --- |
| Docket p.1 | Title page, hackathon duration (2 days), team size (3–5), confidentiality notice | Administrative event metadata, not a product requirement. |
| Docket p.2 | Scope exclusions: building UI, live external integrations, loading 10M profiles on laptop, ETL/data migration | Explicitly out of scope for this version. |
| Docket p.4 | Blank Rule Compliance Check template table | Deliverable template to be completed during design, not a requirement itself. |
| Docket p.5 | Blank Integration Boundary decision table and recommended laptop hardware specs (16–32 GB RAM, 8 cores, 512 GB SSD) | Participant decision template and hackathon environment advice. |
| Docket p.7–p.11 | Detailed task backlogs B1–B82 across Milestones 1–23 | Delivery scheduling tasks, not functional features (specific rules cited inline where unique). |
| Docket p.12 | "Good luck" closing message | Non-requirement closing note. |

## 8. Words and short forms

| Term | Meaning in this project |
| --- | --- |
| DDD | Data-Driven Development lifecycle methodology used to structure project deliverables. |
| OSG | Output Schema Graph — the structured schema template governing Sections 1–9 of this document. |
| TPO | Training and Placement Officer — coordinates campus and fresher hiring pipelines. |
| Gig work | Short-duration, project-based work with defined start/end windows, fixed or rate-based pricing, and one-way bidding. |
| RG1–RG10 | Rule Groups 1 through 10 in Docket Section 5 defining mandatory database standards. |
| E.164 | International public telecommunication numbering format including country code. |
| SCD | Slowly Changing Dimension used in the analytics star schema (MOD-11). |
| RTO / RPO | Recovery Time Objective / Recovery Point Objective for database backup and restore. |
| OLTP | Online Transaction Processing — operational Talentra tables distinct from analytical marts. |
| RBAC | Role-Based Access Control enforced at the database or access layer. |
| Tier 1 / 2 / 3 | Docket Section 4 domain priority tiers: Tier 1 mandatory, Tier 2 expected, Tier 3 optional stretch. |
| Resdex | Naukri.com employer resume database search and outreach product referenced in competitor research. |
| Monster+ | Monster.com guided job posting and campaign product referenced in competitor research. |
| InMail | LinkedIn Recruiter direct candidate messaging feature referenced in competitor research. |

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-12-31 | First version (Trial Run 1 on exact unchanged mentor reference OSG) | 240 items added (12 MOD, 6 SUB, 46 FEA, 46 FR, 10 STK, 12 ACT, 9 ROL, 12 WF, 8 BRQ, 22 BR, 38 ENT, 19 NFR) plus 26 open gaps | Initial Stage 1 Phase 3 Feature Discovery OSG fill from Talentra Docket PDF and competitor research notes | Gemini Helium (Medium), mentor_p3_trial_1 |
