# Feature discovery: Talentra

## 1. Document details

| Detail | Value |
| --- | --- |
| Project | Talentra (Job Search and Demand Management Platform) |
| Source document | `Talentra-Database-Design-Hackathon-Docket.pdf` (version NOT STATED, date NOT STATED); `competitor_research_notes.md` (2026-12-31) |
| OSG version used | 1.0 (Dec 29, 2026, mentor reference OSG) |
| Prepared by | Gemini Helium (Medium), mentor_p3_trial_3 |
| Reviewed by | NOT REVIEWED |
| Document version | 1.0 |

---

## 2. Requirement in numbers

Talentra is an operational and analytical job search and demand management platform designed by Northbridge Workforce Systems to unify permanent, staffing, campus, apprentice, managed remote, consultant sourcing, and gig marketplace workflows at a target scale of 10 million candidate profiles. It serves candidates, gig workers, employers, recruiters, freelance consultants, placement officers (TPO), and platform administrators, with strict database-enforced rules for licensing, devices, append-only financial/audit ledgers, and multilingual UTF-8 data. The biggest gaps are missing Docket Sections 8, 10, and 12 (leaving KPIs, latency targets, and RTO unstated), module/phase ownership conflicts across Docket pages 6–11, and unstated compliance/SLA parameters alongside competitor feature gaps (endorsements, IT skill versions, expected salary/notice period, company culture tab, anonymous mode, and diversity filters).

| ID | Count | Number |
| --- | --- | --- |
| Q1 | Modules | 12 |
| Q2 | Sub-modules | 4 |
| Q3 | Features | 36 |
| Q4 | Functional requirements | 36 |
| Q5 | Stakeholders | 9 |
| Q6 | Actors | 13 |
| Q7 | Roles | 10 |
| Q8 | Workflows | 10 |
| Q9 | Business requirements | 8 |
| Q10 | Business rules | 16 |
| Q11 | Data entities | 30 |
| Q12 | Non-functional requirements (Q13 to Q17 added) | 19 |
| Q13 | Scalability requirements | 2 |
| Q14 | Compliance requirements | 4 |
| Q15 | Security requirements | 6 |
| Q16 | User experience requirements | 3 |
| Q17 | Multi-tenancy requirements | 4 |
| Q18 | Laws and standards | 0 |
| Q19 | Total items (Q1 to Q12 added) | 203 |
| Q20 | Items STATED | 176 |
| Q21 | Items INFERRED | 14 |
| Q22 | Items CONFLICTING | 13 |
| Q23 | Open gaps | 28 |

---

## 3. Functional requirements

### 3.1 Modules and features (F1)

#### Modules and sub-modules (F1.1, F1.2)

| ID | Name | Belongs to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| MOD-01 | Master data | Whole system | STATED | Docket p. 6 | Common (Phase 1), owned by Team. Covers locations, skills, qualifications, industries, job roles, employment/work types, languages, lookup codes, UI translation keys. |
| MOD-02 | Profile | Whole system | STATED | Docket p. 6 | Common (Phase 1), owned by Team. Core candidate profile, resumes, projects, assessments, courses, completion scoring, views, activity, bookmarks, referrals. |
| MOD-03 | Jobs and Applications | Whole system | STATED | Docket p. 6 | Common (Phase 1), owned by Team. Job requirements, questionnaires, publish state, applications, pipeline, shortlists, interviews, offers, joins, rejections. |
| MOD-04 | Administration | Whole system | STATED | Docket p. 6, p. 8 | Individual (Phase 2), owned by Member A. Users, credentials, roles, permissions, identity sessions, audit trail, consent records, blocking lists. |
| MOD-05 | Organisation and account | Whole system | STATED | Docket p. 6, p. 8 | Individual (Phase 2), owned by Member B. Employer/client organisations, locations, tax/reg IDs, verification, recruiter mapping, account admins, hierarchy. |
| MOD-06 | Gig marketplace | Whole system | CONFLICTING | Docket p. 6, p. 8, p. 11 | Listed as Individual (Phase 3) on p. 6, assigned to Phase 2 Milestone 7–10 (Member C) on p. 8, and seeded by Member A on p. 11 (B62). See GAP-04. |
| MOD-07 | Licences, seats, devices and sessions | Whole system | CONFLICTING | Docket p. 6, p. 9, p. 11 | Owner is "Assigned member" on p. 6, Member A in Phase 3 on p. 9, and seeded by Member B on p. 11 (B63). See GAP-05. |
| MOD-08 | Sourcing and consultant requests | Whole system | CONFLICTING | Docket p. 6, p. 9, p. 11 | Owner is "Assigned member" on p. 6, Member B in Phase 3 on p. 9, and seeded by Member B on p. 11 (B63). See GAP-05. |
| MOD-09 | Subscriptions, wallet, payments and download history | Whole system | CONFLICTING | Docket p. 6, p. 9, p. 11 | Owner is "Assigned member" on p. 6, Member C in Phase 3 on p. 9, and seeded by Member B on p. 11 (B63). See GAP-05. |
| MOD-10 | Notifications, preferences and community | Whole system | CONFLICTING | Docket p. 6, p. 10, p. 11 | Listed as Individual (Phase 3) on p. 6, Team (Phase 4) on p. 10, and seeded by Member C on p. 11 (B64). See GAP-06. |
| MOD-11 | Analytics layer and reporting marts | Whole system | CONFLICTING | Docket p. 6, p. 10, p. 11 | Listed as Individual (Phase 3) on p. 6, Team (Phase 4) on p. 10, seeded by Member C on p. 11 (B64), and references missing Section 8. See GAP-01, GAP-06. |
| MOD-12 | Optional stretch coverage (Tier 3) | Whole system | STATED | Docket p. 3, p. 6 | Optional domains not assigned to a core module: salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, feature flags. |
| SUB-01 | Core identity and access | MOD-04 | INFERRED | Docket p. 6, p. 10 | Groups shared team items from B50 (credentials, consent records, identity sessions, audit trail, blocking lists) separately from general admin. |
| SUB-02 | Wallet and credit ledger | MOD-09 | INFERRED | Docket p. 3, p. 6, p. 9 | Isolates append-only wallet balances, credit consumption, and credit-linked profile download history from subscription plan metadata. |
| SUB-03 | Bulk outreach and campaigns | MOD-08 | INFERRED | Docket p. 2, p. 9 | Isolates outreach batches and recipients from one-to-one consultant sourcing requests; parallels Naukri bulk outreach and Monster drip campaigns (`competitor_research_notes.md` Sec 1, 2). |
| SUB-04 | Support and community | MOD-10 | INFERRED | Docket p. 2, p. 3, p. 6 | Groups community posts/reactions, support tickets, FAQs, and referral events separately from notification delivery preferences. |

#### Features (F1.3)

| ID | Feature | Module | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| FEA-01 | Master reference data and enumeration management | MOD-01 | STATED | Docket p. 3, p. 4, p. 6 | Cities, states, countries, skills, qualifications, industries, job roles, employment/work types, languages, lookup codes. INFERRED parity: LinkedIn standardized skill tags (`competitor_research_notes.md` Sec 3). |
| FEA-02 | UI translation key management | MOD-01 | STATED | Docket p. 4, p. 6 | Keyed UI strings with per-language translations and default-language fallback; exceeds competitor English-centric baseline (`competitor_research_notes.md` Sec 4). |
| FEA-03 | Candidate registration, login, and profile building | MOD-02 | STATED | Docket p. 2, p. 3, p. 6 | Personal/contact details, education, work experience, skills, languages. INFERRED parity: overlaps Naukri/Monster/LinkedIn profiles; lacks LinkedIn endorsements, Naukri IT skill versions, expected salary/notice period (`competitor_research_notes.md` Sec 1–4). |
| FEA-04 | Candidate resume creation, versions, and templates | MOD-02 | STATED | Docket p. 2, p. 3, p. 6 | Tier 2. INFERRED parity: Naukri Resume Maker and Monster AI Resume Builder templates (`competitor_research_notes.md` Sec 1, 2). |
| FEA-05 | Candidate self-assessment and course enrolments | MOD-02 | STATED | Docket p. 2, p. 3, p. 6 | Self-assessment in Core Workflows; assessments/scores and course enrolments listed as Tier 2. |
| FEA-06 | Candidate profile projects and completion scoring | MOD-02 | STATED | Docket p. 3, p. 6 | Profile projects (Tier 1: role, duration, outcome) and profile completion scoring (Tier 2). INFERRED parity: Naukri project details (`competitor_research_notes.md` Sec 1). |
| FEA-07 | Profile view history and candidate activity log | MOD-02 | STATED | Docket p. 3, p. 6 | Tier 2. Employer/recruiter profile views and candidate login, update, and resume download events. |
| FEA-08 | Job search and candidate application history | MOD-03 | STATED | Docket p. 2, p. 3, p. 6 | Core Workflow (p. 2) and Tier 2 history (p. 3). INFERRED parity: Monster saved-search alerts and LinkedIn/Naukri search (`competitor_research_notes.md` Sec 1–3). |
| FEA-09 | Job requirement posting and lifecycle management | MOD-03 | STATED | Docket p. 2, p. 3, p. 6 | Tier 1. Posting, status, positions, requirements, publish state, consultant openness across 8 job categories. INFERRED parity: Naukri posting console, Monster+, LinkedIn Jobs (`competitor_research_notes.md` Sec 1–3). |
| FEA-10 | Job requirement questionnaires | MOD-03 | STATED | Docket p. 2, p. 6 | Custom questionnaires attached to job requirements. INFERRED parity: Naukri screening questions and LinkedIn knock-out questions (`competitor_research_notes.md` Sec 1, 3). |
| FEA-11 | Application submission and status pipeline tracking | MOD-03 | STATED | Docket p. 2, p. 3, p. 6 | Tier 1. Pipeline stages: applied, shortlisted, interviewed, offered, joined, rejected. INFERRED parity: Naukri Response Manager tagging (`competitor_research_notes.md` Sec 1). |
| FEA-12 | Employer and recruiter shortlist and bookmark history | MOD-03 | STATED | Docket p. 3, p. 6 | Tier 2. Shortlists and bookmarks for employers and recruiters; referenced by consultant sourcing shortlists. |
| FEA-13 | User, role, and permission management | MOD-04 | STATED | Docket p. 2, p. 3, p. 6, p. 8 | Tier 1. Role-based access enforced in DB/access layer. Sub-roles inside an employer org explicitly out of scope for v1. |
| FEA-14 | Consent record management | SUB-01 | STATED | Docket p. 3, p. 6, p. 10 | Tier 1. Tracks user consent records (purpose and withdrawal details not stated; see GAP-13). |
| FEA-15 | Immutable audit trail and error logging | SUB-01 | STATED | Docket p. 2, p. 3, p. 4, p. 10 | Tier 1. Append-only sensitive action audit trail and system error logs. Exceeds competitors (`competitor_research_notes.md` Sec 4). |
| FEA-16 | Blocking of employers, recruiters, consultants, and companies | SUB-01 | STATED | Docket p. 2, p. 3, p. 6, p. 10 | Core Workflow (p. 2) and Tier 2 blocking lists (p. 3). Hard DB-enforced invisibility exceeds Monster visibility toggles (`competitor_research_notes.md` Sec 2, 4). |
| FEA-17 | Employer and client registration and verification | MOD-05 | STATED | Docket p. 2, p. 3, p. 5, p. 6 | Tier 1. Company details, tax/registration IDs, external verification status. INFERRED note: lacks LinkedIn Company Page culture/Life tab (`competitor_research_notes.md` Sec 3, 4). |
| FEA-18 | Organisation hierarchy, locations, and account administrators | MOD-05 | STATED | Docket p. 3, p. 6, p. 8 | Tier 1. Account profiles, status, hierarchy, locations, and account admins. |
| FEA-19 | Effective-dated recruiter-to-organisation mapping | MOD-05 | STATED | Docket p. 3, p. 6, p. 8 | Tier 1. Maps recruiters to their owning organisation to enforce company-scoped visibility. |
| FEA-20 | Gig worker profile, availability, service offerings, and charge rates | MOD-06 | STATED | Docket p. 2, p. 3, p. 6, p. 8 | Tier 1. Separate profile from permanent/temp candidates. Exceeds Naukri, Monster, and LinkedIn (`competitor_research_notes.md` Sec 4). |
| FEA-21 | Gig request posting, one-way application, acceptance, and non-overlapping assignment | MOD-06 | STATED | Docket p. 2, p. 3, p. 6, p. 8 | Tier 1. Short-duration project windows, fixed/rate pricing, one-way bidding, non-overlapping worker windows. Exceeds all 3 competitors (`competitor_research_notes.md` Sec 4). |
| FEA-22 | Gig worker favourites, blacklists, and ratings | MOD-06 | STATED | Docket p. 2, p. 3, p. 6, p. 8 | Tier 1. Requesters maintain favourite/blacklisted gig workers and rate completed gigs. |
| FEA-23 | Gig fulfilment handoff and external earnings reconciliation | MOD-06 | STATED | Docket p. 2, p. 5, p. 6 | Tier 1. Stores handoff reference, reconciled status, and estimated/total/projected earnings from external fulfilment system. |
| FEA-24 | Subscription licence and seat allocation management | MOD-07 | STATED | Docket p. 3, p. 4, p. 6, p. 9 | Tier 1. Max users per licence, max devices per user, seat allocation. Exceeds Naukri basic quota sharing (`competitor_research_notes.md` Sec 1, 4). |
| FEA-25 | Device registration, active session limit enforcement, and revocation | MOD-07 | STATED | Docket p. 3, p. 4, p. 6, p. 9 | Tier 1. Enforces device limit on concurrent login, tracks login history, logs auditable revocations. Exceeds all 3 competitors (`competitor_research_notes.md` Sec 4). |
| FEA-26 | Consultant sourcing request, openness control, and employer accept/decline | MOD-08 | STATED | Docket p. 2, p. 3, p. 6, p. 9 | Tier 1. Freelance consultant marketplace restricted to consultant-open requirements. Exceeds all 3 competitors (`competitor_research_notes.md` Sec 4). |
| FEA-27 | Bulk candidate outreach batches and recipients | SUB-03 | STATED | Docket p. 2, p. 6, p. 9 | Core Workflow. INFERRED parity: Naukri bulk email/SMS/invites, Monster drip campaigns, LinkedIn InMail (`competitor_research_notes.md` Sec 1–3). |
| FEA-28 | Subscription plans, periods, renewals, cancellations, and entitlements | MOD-09 | STATED | Docket p. 3, p. 4, p. 6, p. 9 | Tier 1. Non-overlapping subscription periods per licence and plan entitlements. |
| FEA-29 | Payment orders, invoices, and refunds | MOD-09 | STATED | Docket p. 3, p. 4, p. 5, p. 6, p. 9 | Tier 1. Payment gateway integration references (no card/bank data stored). |
| FEA-30 | Wallet recharge, append-only ledger, and credit consumption | SUB-02 | STATED | Docket p. 2, p. 3, p. 4, p. 6, p. 9 | Tier 1. Credits consumed for postings, downloads, and outreach; append-only ledger corrections. |
| FEA-31 | Profile download history linked to credit deduction | SUB-02 | STATED | Docket p. 3, p. 4, p. 6, p. 9 | Tier 1. Append-only record of who downloaded which profile, when, and credit deduction. |
| FEA-32 | Notifications, job alerts, language, and privacy preferences | MOD-10 | STATED | Docket p. 2, p. 3, p. 5, p. 6, p. 10 | Tier 1. Channel delivery status via external providers. INFERRED parity: Monster saved-search alerts and visibility settings (`competitor_research_notes.md` Sec 2). |
| FEA-33 | Community posts, reactions, and referral tracking | SUB-04 | STATED | Docket p. 3, p. 6, p. 10 | Tier 2. Community posts/reactions and referral events. INFERRED note: lighter than LinkedIn professional network feed (`competitor_research_notes.md` Sec 3). |
| FEA-34 | Support tickets and FAQs | SUB-04 | CONFLICTING | Docket p. 2, p. 3, p. 6, p. 10 | Listed in Core Workflows (p. 2) but classified as Tier 2 ("should be modelled, or omission justified") on p. 3. See GAP-07. |
| FEA-35 | Analytics star schema, dimensions, facts, and KPI aggregates | MOD-11 | CONFLICTING | Docket p. 6, p. 10 | Required for KPIs in Section 8, but Section 8 is missing from the Docket. See GAP-01. |
| FEA-36 | Tier 3 optional benchmarks, ratings, trending jobs, and feature flags | MOD-12 | STATED | Docket p. 3, p. 5, p. 6 | Optional stretch scope: salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, feature flags. |

#### Functional requirements (F1.4, F1.5, F1.6)

| ID | Feature | The system shall | Priority | Acceptance criterion | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-01 | FEA-01 | Store all master reference data and fixed enumerations in UTF-8 lookup tables with code, localised display name, active flag, and sort order. | Must | Every enumerated column references a lookup table; zero free-text enumerations exist. | STATED | Docket p. 3, p. 4 RG3 | Mandatory per RG3. |
| FR-02 | FEA-02 | Store UI labels as keys with per-language translations and define fallback to a default language. | Must | Querying a missing translation key returns the default-language text rather than the raw key. | STATED | Docket p. 4 RG3, RG7 | UI keys are never displayed to users. |
| FR-03 | FEA-03 | Allow candidates to register, sign in, and maintain personal, contact, education, experience, skill, and language records. | Must | Candidate record persists UTF-8 names up to 150 chars, lowercase email <=254 chars, E.164 phone. | STATED | Docket p. 2, p. 3, p. 4 | Recruiters cannot register candidates on their behalf. |
| FR-04 | FEA-04 | Store multiple resume versions and templates linked to a candidate profile. | Should | Candidate can store at least two distinct resume versions with language recorded where known. | STATED | Docket p. 3, p. 4, p. 6 | Tier 2 domain. |
| FR-05 | FEA-05 | Record candidate self-assessments, assessment scores, and course enrolments. | Should | Assessment score and course enrolment rows link to valid candidate IDs. | STATED | Docket p. 2, p. 3, p. 6 | Tier 2 domain; self-assessment named in Core Workflows. |
| FR-06 | FEA-06 | Store candidate and gig profile projects (role, duration, outcome) and profile completion scores. | Must | Project date ranges pass start <= end check constraint; completion score uses fixed-precision decimal. | STATED | Docket p. 3, p. 4, p. 6 | Profile projects Tier 1; completion scoring Tier 2. |
| FR-07 | FEA-07 | Log append-only profile view events and candidate activity events (login, profile update, resume download). | Should | Each view event records viewer actor, subject candidate, and UTC timestamp; updates/deletes blocked. | STATED | Docket p. 3, p. 4, p. 6 | Tier 2 domain; RG10 mandates append-only view history. |
| FR-08 | FEA-08 | Enable job search across active requirements and retain candidate search and application history. | Must | Search returns matching published jobs; candidate can view full prior application history. | STATED | Docket p. 2, p. 3, p. 6 | Laptop benchmark measures search at 1M profiles / 100k jobs. |
| FR-09 | FEA-09 | Create, publish, update, and close job requirements across all eight job categories including consultant-openness flag. | Must | Job requirement stores positions, publish state, category lookup, and consultant openness boolean (NOT NULL). | STATED | Docket p. 2, p. 3, p. 6 | Eight categories from Docket p. 2. |
| FR-10 | FEA-10 | Attach custom questionnaires to job requirements and store candidate responses. | Should | Questionnaire links via foreign key to job requirement; deleting parent obeys stated FK rule. | STATED | Docket p. 2, p. 6 | Core Workflow. |
| FR-11 | FEA-11 | Track job applications through applied, shortlisted, interviewed, offered, joined, and rejected states. | Must | Application status references lookup enumeration; invalid state transitions are rejected or logged. | STATED | Docket p. 2, p. 3, p. 6 | 100M full-scale target; 5M laptop seed. |
| FR-12 | FEA-12 | Record employer and recruiter shortlist and bookmark history for candidates. | Should | Shortlist entry links employer/recruiter, candidate, and optional job requirement. | STATED | Docket p. 3, p. 6 | Tier 2 domain; referenced by MOD-08. |
| FR-13 | FEA-13 | Enforce role-based access privileges for Super Admin, Admin, Account Admin, Guest, Candidate, Employer, Recruiter, Consultant, and TPO in DB/access layer. | Must | Negative access test proves a user cannot read or modify rows outside their assigned role. | STATED | Docket p. 2, p. 11 B79 | Employer internal sub-roles excluded for v1. |
| FR-14 | FEA-14 | Record user consent records with timestamps and references to user identity. | Must | Every consent record links to a user account with audit columns populated. | STATED | Docket p. 3, p. 6, p. 10 | Purpose/withdrawal rules unstated (GAP-13). |
| FR-15 | FEA-15 | Append every sensitive action and system error to immutable audit/error logs that application users cannot update or delete. | Must | UPDATE and DELETE statements on audit table fail for application database role. | STATED | Docket p. 2, p. 3, p. 4 RG4 | Mandatory append-only rule. |
| FR-16 | FEA-16 | Allow candidates to block employers, recruiters, or consultants and hide the candidate from blocked parties. | Must | Query executed as blocked party returns zero rows for the blocking candidate. | STATED | Docket p. 2, p. 3, p. 10 B59 | Core Workflow + Tier 2 list; hard DB enforcement. |
| FR-17 | FEA-17 | Register employers and client organisations with tax/registration IDs and external verification status. | Must | Tax ID stores country + type code; verification status comes from lookup table. | STATED | Docket p. 2, p. 3, p. 5, p. 6 | Verification outcome referenced from external service. |
| FR-18 | FEA-18 | Manage organisation hierarchy, office locations, account status, and account administrators. | Must | Hierarchy links child to parent organisation without orphan foreign keys. | STATED | Docket p. 3, p. 6, p. 8 | Supports multi-org scoping. |
| FR-19 | FEA-19 | Map recruiters to their owning organisation with effective dates so recruiters see only assigned company jobs. | Must | Recruiter query excludes requirements not assigned to their active mapped organisation. | STATED | Docket p. 2, p. 3, p. 8 B34 | Effective-dated mapping required. |
| FR-20 | FEA-20 | Maintain a distinct gig worker profile containing availability, service offerings, and charge rates. | Must | Charge rate uses fixed-precision decimal with companion currency code; availability uses valid date ranges. | STATED | Docket p. 2, p. 3, p. 8 | Distinct from permanent/temp candidate profile. |
| FR-21 | FEA-21 | Support gig request posting, one-way gig applications, requester accept/reject, and non-overlapping assignment windows. | Must | Overlapping gig assignments for the same gig worker are rejected by DB constraint or locking. | STATED | Docket p. 2, p. 3, p. 8 B35 | Bids never flow from requester to worker. |
| FR-22 | FEA-22 | Store requester favourite lists, blacklists for gig workers, and completed gig ratings. | Must | Rating row references completed gig assignment and requester; blacklist prevents future assignment. | STATED | Docket p. 2, p. 3, p. 8 | Tier 1 gig marketplace scope. |
| FR-23 | FEA-23 | Record external gig fulfilment handoff references, reconciled assignment status, and estimated/total/projected earnings. | Must | Earnings store fixed-precision decimal + currency and mark external fulfilment system as owner. | STATED | Docket p. 2, p. 5, p. 6 | Does not run fulfilment internally. |
| FR-24 | FEA-24 | Store subscription licences with positive-integer limits for max users and max devices per user, plus seat allocations. | Must | CHECK constraints reject zero or negative values for max users and max devices per user. | STATED | Docket p. 3, p. 4 RG9, p. 9 | Concurrent seat allocation enforced in DB. |
| FR-25 | FEA-25 | Track registered devices, active sessions, login attempts, and enforce device limits at login with auditable revocations. | Must | Concurrent login exceeding max devices is blocked and logged in the audit trail; revoked sessions release slot. | STATED | Docket p. 3, p. 4 RG9, p. 9 B45 | Must exclude expired/revoked sessions from active count. |
| FR-26 | FEA-26 | Manage consultant sourcing requests restricted to consultant-open job requirements, with employer accept/decline. | Must | Constraint/rule rejects consultant sourcing request against a requirement with consultant_open = false. | STATED | Docket p. 2, p. 3, p. 9 B46 | Links sourcing shortlists to MOD-03 shortlist. |
| FR-27 | FEA-27 | Create bulk candidate outreach batches and track delivery status per recipient. | Should | Each outreach batch stores sender, credit consumption reference, and per-recipient status. | STATED | Docket p. 2, p. 6, p. 9 | Core Workflow. |
| FR-28 | FEA-28 | Manage subscription plans, entitlements, renewals, cancellations, and non-overlapping subscription periods per licence. | Must | Overlapping subscription period for the same licence is rejected by DB constraint or exclusion rule. | STATED | Docket p. 3, p. 4 RG10, p. 9 B47 | Required per RG10. |
| FR-29 | FEA-29 | Record payment orders, statuses, invoices, and refunds using gateway references without storing card or bank numbers. | Must | Zero raw card/bank numbers stored; amounts use fixed-precision decimal + currency code. | STATED | Docket p. 3, p. 4, p. 5, p. 9 | Payment gateway boundary rule. |
| FR-30 | FEA-30 | Maintain append-only wallet ledgers for recharges, credits consumed (postings, downloads, outreach), and correcting entries. | Must | UPDATE/DELETE blocked on ledger; corrections insert a new row referencing the original entry. | STATED | Docket p. 2, p. 3, p. 4 RG10 | Required per RG10. |
| FR-31 | FEA-31 | Record append-only profile download events linking actor, subject candidate, UTC timestamp, and credit deduction. | Must | Download event cannot be updated/deleted; links to ledger entry where credits apply. | STATED | Docket p. 3, p. 4 RG10, p. 9 | Tier 1 mandatory domain. |
| FR-32 | FEA-32 | Store notification, job alert, language, and privacy preferences plus outbound delivery status records. | Must | Delivery table supports high-volume writes and stores delivery status without oversized bodies. | STATED | Docket p. 2, p. 3, p. 5, p. 10 B57 | External email/SMS/messaging providers. |
| FR-33 | FEA-33 | Store community posts, reactions, and referral tracking events. | Should | Post-to-reaction and referral links enforce valid foreign keys. | STATED | Docket p. 3, p. 6, p. 10 | Tier 2 domains. |
| FR-34 | FEA-34 | Store support tickets and FAQs linked to users and categories. | Could | Ticket status references lookup table; FAQ supports keyed/localised content. | CONFLICTING | Docket p. 2, p. 3, p. 6, p. 10 | Core Workflow (p. 2) vs Tier 2 (p. 3). See GAP-07. |
| FR-35 | FEA-35 | Populate analytical star schema dimensions, facts, and aggregates prefixed to separate them from transactional tables. | Should | Analytical objects follow RG8 prefixing and define slowly changing dimension keys and refresh rules. | CONFLICTING | Docket p. 4 RG8, p. 6, p. 10 | References missing Section 8 KPIs. See GAP-01. |
| FR-36 | FEA-36 | Support optional Tier 3 reference data (salary benchmarks, company ratings, trending jobs, dashboard aggregates, feature flags) in a clearly labelled module. | Could | External company review/salary records include source attribution and refresh date. | STATED | Docket p. 3, p. 5, p. 6 | Optional stretch coverage. |

---

### 3.2 Roles and actors (F2)

#### Stakeholders (F2.1)

| ID | Stakeholder | Status | Source | Note |
| --- | --- | --- | --- | --- |
| STK-01 | Northbridge Workforce Systems | STATED | Docket p. 1, p. 2 | Platform owner and hackathon sponsor operating legacy systems. |
| STK-02 | Candidates (permanent, temporary, fresher, apprentice) | STATED | Docket p. 2 | Primary job-seeking user group across non-gig categories. |
| STK-03 | Gig workers | STATED | Docket p. 2 | Distinct short-duration project-based worker group (primary revenue category). |
| STK-04 | Employers and client organisations | STATED | Docket p. 2 | Post job/gig requirements, pay subscriptions/credits, hire or engage workers. |
| STK-05 | Recruiters | STATED | Docket p. 2 | Source candidates for assigned organisations within licence and blocking rules. |
| STK-06 | Freelance consultants | STATED | Docket p. 2 | Source candidates for consultant-open job requirements via marketplace. |
| STK-07 | Placement Officers (TPO) | STATED | Docket p. 2 | Campus and fresher hiring participants named in platform purpose and actors. |
| STK-08 | Platform administrators (Super Admin, Admin, Account Admin) | STATED | Docket p. 2, p. 3 | Govern platform, organisations, licences, audit trails, and access. |
| STK-09 | Auditors and compliance reviewers | INFERRED | Docket p. 2, p. 4 | Implied by audit trail, RG4/RG6, rule compliance table, and panel defence audit evidence. |

#### Actors (F2.2, F2.3, F2.6)

| ID | Actor | Actor type | Roles held | Goal | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ACT-01 | Super Admin | Person | ROL-01 | Govern global platform settings, roles, licences, and audit visibility. | STATED | Docket p. 2 | Highest administrative privilege. |
| ACT-02 | Admin | Person | ROL-02 | Administer operational users, verification, master data, and support. | STATED | Docket p. 2 | Platform-level admin. |
| ACT-03 | Account Admin | Person | ROL-03 | Manage owning organisation profile, status, mapped recruiters, and licence seats. | STATED | Docket p. 2, p. 3, p. 6 | Scoped to own account/organisation. |
| ACT-04 | Guest | Person | ROL-04 | Browse public job listings and FAQs prior to registration. | STATED | Docket p. 2 | Unauthenticated visitor. |
| ACT-05 | Candidate | Person | ROL-05 | Build profile/resume, search and apply to jobs, manage alerts and blocks. | STATED | Docket p. 2 | Cannot be registered by recruiters. |
| ACT-06 | Employer | Person | ROL-06 | Register organisation, post jobs/gigs, accept/decline consultants, manage wallet. | STATED | Docket p. 2 | Internal sub-roles out of scope for v1. |
| ACT-07 | Recruiter | Person | ROL-07 | View/act on assigned company jobs, source candidates, run outreach, download profiles. | STATED | Docket p. 2 | Scoped to mapped organisation only. |
| ACT-08 | Consultant | Person | ROL-08 | Request to source and submit candidates on consultant-open job requirements. | STATED | Docket p. 2 | Blocked if requirement is not open to consultants. |
| ACT-09 | Placement Officer (TPO) | Person | ROL-09 | Participate in campus and fresher hiring workflows. | STATED | Docket p. 2 | Exact TPO-specific permissions NOT STATED (GAP-10). |
| ACT-10 | Gig Worker | Person | ROL-10 | Maintain gig profile/rates/availability, apply to gig requests, track external earnings. | INFERRED | Docket p. 2 | Derived because Docket mandates a separate gig worker profile from permanent/temp candidates. |
| ACT-11 | Payment Gateway | External system | NOT APPLICABLE | Process payment orders, refunds, and return transaction references. | STATED | Docket p. 5 | Does not send raw card/bank data to Talentra. |
| ACT-12 | Gig Fulfilment System | External system | NOT APPLICABLE | Execute accepted gig assignments and supply reconciled earnings figures. | STATED | Docket p. 2, p. 5 | Source of truth for fulfilment and earnings. |
| ACT-13 | Retention and Aggregation Job | Scheduled job | NOT APPLICABLE | Enforce inactivity/deletion retention rules and refresh analytical aggregates. | INFERRED | Docket p. 4 RG4, p. 10 B58 | Docket states retention implemented in schema or scheduled process. |

#### Roles (F2.4)

| ID | Role | Status | Source | Note |
| --- | --- | --- | --- | --- |
| ROL-01 | Super Admin | STATED | Docket p. 2 | Full platform governance and audit inspection rights. |
| ROL-02 | Admin | STATED | Docket p. 2 | Operational administration excluding unstated super-admin restrictions. |
| ROL-03 | Account Admin | STATED | Docket p. 2, p. 3, p. 6 | Organisation-level account and seat administrator. |
| ROL-04 | Guest | STATED | Docket p. 2 | Public read-only access prior to sign-in. |
| ROL-05 | Candidate | STATED | Docket p. 2 | Standard job-seeker role for non-gig roles. |
| ROL-06 | Employer | STATED | Docket p. 2 | Hiring organisation role; internal sub-roles (posting/interviewing/pipeline) explicitly excluded for v1. |
| ROL-07 | Recruiter | STATED | Docket p. 2 | Assigned-company recruiting and candidate sourcing role. |
| ROL-08 | Consultant | STATED | Docket p. 2 | Freelance recruiter role limited to consultant-open requirements. |
| ROL-09 | Placement Officer (TPO) | STATED | Docket p. 2 | Campus/fresher hiring officer role; granular matrix NOT STATED (GAP-10). |
| ROL-10 | Gig Worker | INFERRED | Docket p. 2 | Distinct worker role for gig profile, availability, rates, and one-way gig applications. |

#### Permissions (F2.5)

| Role | Feature | Permission | Source |
| --- | --- | --- | --- |
| ROL-01 | FEA-01 | View, Create, Edit, Delete | Docket p. 2, p. 6 (INFERRED scope) |
| ROL-01 | FEA-02 | View, Create, Edit, Delete | Docket p. 2, p. 4 RG7 (INFERRED scope) |
| ROL-01 | FEA-13 | View, Create, Edit, Approve, Delete | Docket p. 2 |
| ROL-01 | FEA-15 | View | Docket p. 2, p. 4 RG4 (append-only) |
| ROL-01 | FEA-24 | View, Create, Edit, Approve | Docket p. 3, p. 4 RG9 |
| ROL-01 | FEA-25 | View, Edit | Docket p. 4 RG9 (revocation auditable) |
| ROL-01 | FEA-35 | View | Docket p. 6, p. 10 |
| ROL-02 | FEA-17 | View, Approve | Docket p. 2, p. 3 (INFERRED verification owner) |
| ROL-02 | FEA-34 | View, Edit | Docket p. 2, p. 3 |
| ROL-02 | FEA-36 | View, Create, Edit | Docket p. 3, p. 6 |
| ROL-03 | FEA-18 | View, Edit | Docket p. 3, p. 6 |
| ROL-03 | FEA-19 | View, Create, Edit, Delete | Docket p. 3, p. 6 |
| ROL-03 | FEA-24 | View, Edit | Docket p. 3, p. 4 RG9 |
| ROL-03 | FEA-25 | View, Edit | Docket p. 4 RG9 (revoke org device/session) |
| ROL-04 | FEA-08 | View | Docket p. 2 (public listings) |
| ROL-04 | FEA-34 | View | Docket p. 2 (public FAQs) |
| ROL-05 | FEA-03 | View, Create, Edit | Docket p. 2 |
| ROL-05 | FEA-04 | View, Create, Edit, Delete | Docket p. 2, p. 3 |
| ROL-05 | FEA-05 | View, Create, Edit | Docket p. 2, p. 3 |
| ROL-05 | FEA-06 | View, Create, Edit, Delete | Docket p. 3 |
| ROL-05 | FEA-07 | View | Docket p. 3 |
| ROL-05 | FEA-08 | View | Docket p. 2, p. 3 |
| ROL-05 | FEA-11 | View, Create | Docket p. 2 |
| ROL-05 | FEA-14 | View, Create, Edit | Docket p. 3 |
| ROL-05 | FEA-16 | View, Create, Delete | Docket p. 2 |
| ROL-05 | FEA-32 | View, Create, Edit | Docket p. 2, p. 3 |
| ROL-05 | FEA-33 | View, Create, Edit | Docket p. 3 |
| ROL-05 | FEA-34 | View, Create | Docket p. 2, p. 3 |
| ROL-06 | FEA-09 | View, Create, Edit | Docket p. 2 |
| ROL-06 | FEA-10 | View, Create, Edit, Delete | Docket p. 2 |
| ROL-06 | FEA-11 | View, Edit, Approve | Docket p. 2, p. 3 |
| ROL-06 | FEA-12 | View, Create, Edit, Delete | Docket p. 3 |
| ROL-06 | FEA-16 | View, Create, Delete | Docket p. 2 |
| ROL-06 | FEA-17 | View, Create, Edit | Docket p. 2 |
| ROL-06 | FEA-21 | View, Create, Edit, Approve | Docket p. 2 |
| ROL-06 | FEA-22 | View, Create, Edit, Delete | Docket p. 2 |
| ROL-06 | FEA-23 | View | Docket p. 2, p. 5 |
| ROL-06 | FEA-26 | View, Approve | Docket p. 2 |
| ROL-06 | FEA-27 | View, Create | Docket p. 2 |
| ROL-06 | FEA-28 | View, Create, Edit | Docket p. 3 |
| ROL-06 | FEA-29 | View, Create | Docket p. 3 |
| ROL-06 | FEA-30 | View, Create | Docket p. 2, p. 3 |
| ROL-06 | FEA-31 | View, Create | Docket p. 3, p. 4 RG10 |
| ROL-07 | FEA-09 | View | Docket p. 2 (assigned company only) |
| ROL-07 | FEA-11 | View, Edit | Docket p. 2, p. 3 (assigned company only) |
| ROL-07 | FEA-12 | View, Create, Edit, Delete | Docket p. 3 |
| ROL-07 | FEA-27 | View, Create | Docket p. 2 |
| ROL-07 | FEA-31 | View, Create | Docket p. 3, p. 4 RG10 |
| ROL-08 | FEA-09 | View | Docket p. 2 (consultant-open only) |
| ROL-08 | FEA-26 | View, Create | Docket p. 2 |
| ROL-09 | FEA-08 | View | Docket p. 2 (INFERRED campus scope) |
| ROL-09 | FEA-11 | View | Docket p. 2 (INFERRED campus scope; see GAP-10) |
| ROL-10 | FEA-20 | View, Create, Edit | Docket p. 2 |
| ROL-10 | FEA-21 | View, Create | Docket p. 2 (one-way apply only) |
| ROL-10 | FEA-22 | View | Docket p. 2 |
| ROL-10 | FEA-23 | View | Docket p. 2, p. 5 (external earnings) |

---

### 3.3 Workflows (F3)

#### Workflows (F3.1, F3.2, F3.6)

| ID | Workflow | Trigger | End state | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01 | Candidate onboarding, profile, resume, and self-assessment | Candidate starts registration | Active candidate profile with resume version and optional self-assessment | STATED | Docket p. 2 | Core Workflow 1. |
| WF-02 | Job search, application, and status tracking | Candidate searches active job requirements | Application reaches terminal pipeline state (joined or rejected) | STATED | Docket p. 2 | Core Workflow 2. |
| WF-03 | Employer registration, verification, and job posting with questionnaire | Employer submits organisation registration | Verified organisation with published job requirement and attached questionnaire | STATED | Docket p. 2 | Core Workflow 3 & 4. |
| WF-04 | Candidate sourcing and bulk outreach | Employer or recruiter initiates sourcing search | Outreach batch delivered and profile download credits logged | STATED | Docket p. 2 | Core Workflow 5 & 8. |
| WF-05 | Consultant sourcing request and employer decision | Consultant requests to source for a job | Request accepted (sourcing active) or declined by employer | STATED | Docket p. 2 | Core Workflow 6. |
| WF-06 | Gig request, one-way application, external fulfilment, and rating | Employer posts gig request with window and price | Completed gig rated and external earnings reconciled | STATED | Docket p. 2 | Distinct primary-revenue gig lifecycle. |
| WF-07 | User and company blocking | Candidate blocks an employer, recruiter, or consultant | Blocked party receives zero visibility of blocking candidate | STATED | Docket p. 2 | Core Workflow 7. |
| WF-08 | Wallet recharge, credit consumption, and profile download | Employer initiates wallet recharge | Append-only ledger updated and download event linked to credit deduction | STATED | Docket p. 2, p. 3 | Core Workflow 8. |
| WF-09 | Concurrent login and device limit enforcement | User attempts sign-in from a device | Active session created within limit, or login blocked and audited | STATED | Docket p. 4 RG9, p. 9 B45 | DB-enforced concurrency rule. |
| WF-10 | Notifications, job alerts, and support tickets | Matching job posted, event occurs, or user files ticket | Delivery status recorded and/or support ticket logged | CONFLICTING | Docket p. 2, p. 3 | Support tickets Core Workflow (p. 2) vs Tier 2 (p. 3). See GAP-07. |

#### Steps (F3.3, F3.4, F3.5)

| Step | Action | Actor | Feature | Decision | Exception | Source |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01.1 | Register account, capture credentials, and record consent | ACT-05 | FEA-03 | If email already exists, reject duplicate; else create user | Return validation error; log failed attempt | Docket p. 2, p. 4 |
| WF-01.2 | Complete profile core (education, experience, skills, languages, projects) | ACT-05 | FEA-03 | NONE | Reject invalid date ranges or malformed E.164 phone | Docket p. 2, p. 4 |
| WF-01.3 | Create/upload resume version and optionally complete self-assessment | ACT-05 | FEA-04 | If self-assessment chosen, record score; else skip | Missing language tag stored as unknown, not sentinel | Docket p. 2, p. 3 |
| WF-02.1 | Search published job requirements by filters | ACT-05 | FEA-08 | Exclude requirements from blocked parties (if applicable) | Return empty result set if no matches | Docket p. 2, p. 3 |
| WF-02.2 | Submit application and questionnaire responses | ACT-05 | FEA-11 | If questionnaire attached, require answers; else submit directly | Reject duplicate or closed-job application | Docket p. 2 |
| WF-02.3 | Advance pipeline (shortlisted, interviewed, offered, joined, rejected) | ACT-06 | FEA-11 | Accept progresses stage; reject terminates pipeline | Log status change in audit trail | Docket p. 2, p. 3 |
| WF-03.1 | Submit organisation profile and tax/registration identifiers | ACT-06 | FEA-17 | External verification passes -> Verified; else Pending/Rejected | External service down -> queue retry, hold Pending | Docket p. 2, p. 5 |
| WF-03.2 | Create job requirement, set consultant-open flag, attach questionnaire | ACT-06 | FEA-09 | If consultant_open = true, visible to consultants; else private | Reject invalid position count or date window | Docket p. 2 |
| WF-03.3 | Publish requirement and assign mapped recruiters | ACT-03 | FEA-19 | NONE | Reject recruiter mapping outside owning organisation | Docket p. 2, p. 8 |
| WF-04.1 | Search candidate profiles respecting active blocking rules | ACT-07 | FEA-07 | Filter out candidates who blocked actor or actor's company | Log search/view event in append-only history | Docket p. 2, p. 3 |
| WF-04.2 | Download candidate profile with wallet credit deduction | ACT-07 | FEA-31 | If sufficient wallet balance, deduct credit and log; else block | Append error event on insufficient balance | Docket p. 2, p. 4 RG10 |
| WF-04.3 | Dispatch bulk outreach batch via messaging provider | ACT-07 | FEA-27 | NONE | Provider outage -> store pending delivery status for retry | Docket p. 2, p. 5 |
| WF-05.1 | Discover consultant-open job requirements | ACT-08 | FEA-09 | Show only consultant_open = true requirements | Return empty if none open | Docket p. 2 |
| WF-05.2 | Submit consultant sourcing request | ACT-08 | FEA-26 | Validate consultant_open = true at DB/rule layer | Reject and audit attempt on closed requirement | Docket p. 2, p. 9 B46 |
| WF-05.3 | Accept or decline sourcing request | ACT-06 | FEA-26 | Accept -> unlock shortlisting; Decline -> close request | Notify consultant of decision | Docket p. 2 |
| WF-06.1 | Post gig request with start/end window and fixed/rate price | ACT-06 | FEA-21 | Validate start <= end and price >= 0 with currency | Reject invalid window or missing currency | Docket p. 2, p. 4 |
| WF-06.2 | Gig worker submits one-way application | ACT-10 | FEA-21 | Block if worker is blacklisted by requester | Reject reverse bidding from requester | Docket p. 2 |
| WF-06.3 | Requester accepts application and checks window overlap | ACT-06 | FEA-21 | If no overlapping assignment for worker, assign; else reject | DB constraint/lock prevents double-booking | Docket p. 2, p. 8 B35 |
| WF-06.4 | Hand off accepted gig to external fulfilment and reconcile earnings | ACT-12 | FEA-23 | Store handoff reference and external earnings status | External system down -> keep pending reconciliation | Docket p. 2, p. 5 |
| WF-06.5 | Rate completed gig assignment | ACT-06 | FEA-22 | NONE | Reject rating before completion status | Docket p. 2 |
| WF-07.1 | Candidate selects employer, recruiter, or consultant to block | ACT-05 | FEA-16 | Insert blocking entry; exclude candidate from target queries | Audit sensitive privacy action | Docket p. 2, p. 10 B59 |
| WF-08.1 | Initiate wallet recharge via external payment gateway | ACT-06 | FEA-29 | Gateway succeeds -> append ledger credit; fail -> record failed order | Idempotency key prevents double-crediting | Docket p. 2, p. 4, p. 5 |
| WF-08.2 | Consume credits for posting, download, or outreach | ACT-06 | FEA-30 | Check balance >= cost; append debit entry | Never update/delete existing ledger row | Docket p. 2, p. 4 RG10 |
| WF-09.1 | User submits login credentials with device identifier | ACT-05 | FEA-25 | Count active non-expired/non-revoked sessions vs licence max_devices | Exceeds limit -> reject login and log audit event | Docket p. 4 RG9, p. 9 B45 |
| WF-09.2 | Revoke an existing device or session | ACT-03 | FEA-25 | Mark session revoked; release device slot | Record revocation in append-only audit trail | Docket p. 4 RG9 |
| WF-10.1 | Match job alert preferences and queue notifications | ACT-13 | FEA-32 | Send via configured channel (email/SMS/messaging) | Store failed delivery status without oversized body | Docket p. 2, p. 5 |
| WF-10.2 | Submit and triage support ticket or view FAQ | ACT-05 | FEA-34 | NONE | Log error if category lookup invalid | Docket p. 2, p. 3 |

---

### 3.4 Business requirements and rules (F4)

#### Business requirements (F4.1, F4.2)

| ID | Business requirement | Success measure | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| BRQ-01 | Replace fragmented legacy systems with a single operational and analytical database view of the hiring pipeline. | 1 unified schema covering 11 core modules and 100% of Tier 1 domains. | STATED | Docket p. 2, p. 3, p. 6 | Resolves legacy inconsistency problem statement. |
| BRQ-02 | Support transactional and analytical scale from laptop seed to full production target. | Laptop seed: 1M profiles / 100k jobs / 5M apps; full-scale extrapolation: 10M / 1M / 100M. | STATED | Docket p. 2, p. 5 | Extrapolation must be grounded in measured laptop baseline. |
| BRQ-03 | Operate an integrated gig marketplace as the primary revenue category. | 100% of gig rules modelled (separate profile, one-way bidding, external handoff/earnings, ratings). | STATED | Docket p. 2 | Differentiates Talentra from Naukri, Monster, LinkedIn (`competitor_research_notes.md` Sec 4). |
| BRQ-04 | Enforce access control, candidate blocking, and auditability at the database/access layer. | 100% of negative access tests pass; 0 UPDATE/DELETE allowed on audit trail. | STATED | Docket p. 2, p. 4, p. 11 | Mandatory security baseline. |
| BRQ-05 | Enforce subscription licence seat limits and concurrent device session limits reliably. | 0 active sessions exceeding licence max_devices under concurrent login tests. | STATED | Docket p. 4 RG9, p. 9 | Prevents credential sharing / licence leakage. |
| BRQ-06 | Guarantee immutable financial, wallet, view, and download history integrity. | 0 UPDATE/DELETE operations permitted on payment, wallet, view, and download tables. | STATED | Docket p. 4 RG10 | Corrections via referencing ledger entries only. |
| BRQ-07 | Support multilingual UI data and UTF-8 user-entered content end to end. | 100% UTF-8 storage; 0 raw UI keys exposed to users; default-language fallback defined. | STATED | Docket p. 2, p. 4 RG7 | Specific language list NOT STATED (GAP-19). |
| BRQ-08 | Exceed candidate and employer profile coverage of Naukri, Monster, and LinkedIn in priority domains. | Benchmark table completed across all 3 competitors; priority gaps logged and resolved or justified. | STATED | Docket p. 3 | Evidence in `competitor_research_notes.md` Sec 1–4. |

#### Business rules (F4.3 to F4.6)

| ID | Business rule | Condition | Outcome | Rule exception | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BR-01 | Recruiter company scoping | Recruiter queries or acts on a job requirement | Must only see/act on requirements assigned to their own mapped company | NONE | STATED | Docket p. 2 | Enforced in DB/access layer, not UI only. |
| BR-02 | Consultant openness restriction | Consultant views or requests to source a job requirement | Allowed only when requirement is marked open to consultants | NONE | STATED | Docket p. 2, p. 9 B46 | Enforced by DB/access rule. |
| BR-03 | Candidate blocking invisibility | Candidate blocks an employer, recruiter, or consultant | Blocked party must not see the blocking candidate | NONE | STATED | Docket p. 2, p. 10 B59 | Stronger than Monster visibility toggle. |
| BR-04 | No recruiter-initiated candidate registration | Recruiter interacts with prospective candidate | Recruiter may only contact candidates; cannot register on their behalf | NONE | STATED | Docket p. 2 | Strict consent/ownership boundary. |
| BR-05 | Mandatory sensitive action audit | Any sensitive action, revocation, or limit breach occurs | Record event in append-only audit trail | NONE | STATED | Docket p. 2, p. 4 RG4 | Application users cannot update/delete audit rows. |
| BR-06 | One-way gig bidding | Gig request is published | Gig workers apply; requester accepts or rejects; bids do not flow both ways | NONE | STATED | Docket p. 2 | Core gig marketplace constraint. |
| BR-07 | Non-overlapping gig windows | Gig worker is assigned to a gig request | Start/end window cannot overlap another active assignment for the same worker | NONE | STATED | Docket p. 8 B35 | Enforced via constraint or locking. |
| BR-08 | External gig fulfilment and earnings boundary | Gig application is accepted | Platform stores handoff reference and reconciled external earnings; does not execute fulfilment | NONE | STATED | Docket p. 2, p. 5 | External system is source of truth. |
| BR-09 | Positive-integer licence limits | Licence record is created or updated | Max users per licence and max devices per user must be explicit positive integers | NONE | STATED | Docket p. 4 RG9 | Enforced via CHECK constraints. |
| BR-10 | Device limit at login | User attempts login | Active sessions (excluding expired/revoked) must not exceed licence max_devices; excess attempt audited | NONE | STATED | Docket p. 4 RG9, p. 9 B45 | Enforced under concurrent logins. |
| BR-11 | Append-only payment and wallet ledgers | Payment or wallet correction is required | Insert a new ledger entry referencing the original; never update or delete existing row | NONE | STATED | Docket p. 4 RG10 | Financial integrity mandate. |
| BR-12 | Non-overlapping subscription periods | Subscription period created/updated for a licence | Periods must not overlap for the same licence | NONE | STATED | Docket p. 4 RG10, p. 9 B47 | Enforced by DB constraint/exclusion rule where supported. |
| BR-13 | Append-only view and download history | Employer/recruiter views or downloads a candidate profile | Insert immutable event with actor, subject, UTC timestamp, and credit deduction if applicable | NONE | STATED | Docket p. 4 RG10 | Cannot be updated or deleted. |
| BR-14 | Naming, keys, and RG3 standard domains | Any schema object or column is defined | snake_case singular tables, surrogate PK `id`, FK `table_id`, RG3 domains (E.164, lowercase email, fixed decimal money + currency) | Documented deviation with reason and risk in justification doc | STATED | Docket p. 4 RG1–RG3 | Undocumented deviation scored as defect. |
| BR-15 | Audit columns, delete policy, and nullability | Any business entity is modelled | Include `created_at/by`, `updated_at/by`, soft/hard delete class, justified nullability, no sentinel values (0, "NA", "") | NONE | STATED | Docket p. 4 RG4–RG5 | Unknown vs N/A kept distinct. |
| BR-16 | Multilingual lookup enumerations | Column holds a fixed set of values | Store in lookup table with code, localised display name, active flag, sort order; no free-text enums | NONE | STATED | Docket p. 4 RG3, RG7 | Supports end-to-end UTF-8 localisation. |

---

### 3.5 Data entities (F5)

#### Entities (F5.1, F5.2, F5.4, F5.5, F5.6)

| ID | Entity | Key attributes | Stages | Data source | Sensitivity | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ENT-01 | Master Reference Lookup | id, lookup_type, code, display_name_key, active_flag, sort_order | Active, Inactive | User entry | Public | STATED | Docket p. 3, p. 4, p. 6 | Cities, states, countries, skills, roles, employment/work types, enums. |
| ENT-02 | UI Translation | id, ui_key, language_code, translated_text | Active, Deprecated | User entry | Public | STATED | Docket p. 4 RG7, p. 6 | Keyed translations with default-language fallback. |
| ENT-03 | User Account | id, email, phone_e164, country_code, status, preferred_language | Active, Suspended, Deleted | User entry | Personal | STATED | Docket p. 3, p. 4, p. 6 | Lowercase unique email <=254 chars. |
| ENT-04 | Credential | id, user_id, password_hash, hash_algo, updated_at | Active, Rotated, Locked | User entry | Sensitive | STATED | Docket p. 3, p. 10 B56 | Never stored in clear text. |
| ENT-05 | Role and Permission | id, role_code, feature_code, permission_type | Active, Inactive | User entry | Internal | STATED | Docket p. 3, p. 6, p. 8 | Enforces RBAC matrix. |
| ENT-06 | Consent Record | id, user_id, consent_type, granted_at, withdrawn_at | Granted, Withdrawn | User entry | Personal | STATED | Docket p. 3, p. 6, p. 10 | Purpose/withdrawal specifics NOT STATED (GAP-13). |
| ENT-07 | Blocking Entry | id, blocker_id, blocked_party_id, blocked_party_type, created_at | Active, Removed | User entry | Personal | STATED | Docket p. 2, p. 3, p. 10 | Hard DB-enforced invisibility. |
| ENT-08 | Audit Event | id, actor_id, action_code, target_entity, target_id, occurred_at | Appended | Calculated | Internal | STATED | Docket p. 2, p. 3, p. 4, p. 10 | Append-only; also covers error logs. |
| ENT-09 | Candidate Profile | id, user_id, full_name, education, experience, skills, languages | Draft, Active, Inactive, Deleted | User entry | Personal | STATED | Docket p. 2, p. 3, p. 6 | Competitor benchmark note: lacks Naukri IT skill versions, expected salary/notice period, LinkedIn endorsements (`competitor_research_notes.md` Sec 1–4). |
| ENT-10 | Resume Version | id, candidate_profile_id, template_code, language_code, body_text | Draft, Active, Archived | User entry | Personal | STATED | Docket p. 3, p. 4, p. 6 | Tier 2 domain. |
| ENT-11 | Profile Project | id, candidate_or_gig_id, role_title, start_date, end_date, outcome | Active, Completed | User entry | Personal | STATED | Docket p. 3, p. 6 | Covers candidate and gig projects. |
| ENT-12 | Assessment and Course Enrolment | id, candidate_profile_id, item_type, score, status | Enrolled, Completed | User entry | Personal | STATED | Docket p. 2, p. 3, p. 6 | Tier 2 domain; fixed-precision score. |
| ENT-13 | Employer Organisation | id, legal_name, parent_org_id, tax_id, country_code, verification_status | Pending, Verified, Suspended | External system | Sensitive | STATED | Docket p. 2, p. 3, p. 5, p. 8 | Tax/reg IDs require Sensitive tagging & encryption/masking. |
| ENT-14 | Recruiter Mapping | id, recruiter_user_id, organisation_id, effective_from, effective_to | Active, Ended | User entry | Internal | STATED | Docket p. 3, p. 6, p. 8 B34 | Effective-dated mapping. |
| ENT-15 | Job Requirement | id, organisation_id, job_category_code, positions, publish_state, consultant_open | Draft, Published, Closed | User entry | Public | STATED | Docket p. 2, p. 3, p. 6 | Eight categories from Docket p. 2. |
| ENT-16 | Job Questionnaire | id, job_requirement_id, question_text, response_type, required_flag | Active, Archived | User entry | Internal | STATED | Docket p. 2, p. 6 | Attached to job requirements. |
| ENT-17 | Application | id, job_requirement_id, candidate_profile_id, status_code, applied_at | Applied, Shortlisted, Interviewed, Offered, Joined, Rejected | User entry | Personal | STATED | Docket p. 2, p. 3, p. 6 | 100M full-scale / 5M laptop seed target. |
| ENT-18 | Gig Worker Profile | id, user_id, availability_window, service_offerings, charge_rate, currency_code | Draft, Active, Inactive | User entry | Personal | STATED | Docket p. 2, p. 3, p. 8 | Separate from permanent/temp candidate profile. |
| ENT-19 | Gig Request | id, organisation_id, start_at, end_at, pricing_type, price_amount, currency_code | Draft, Open, Assigned, Completed, Closed | User entry | Internal | STATED | Docket p. 2, p. 3, p. 8 | Short-duration project window. |
| ENT-20 | Gig Application and Assignment | id, gig_request_id, gig_worker_id, status_code, handoff_ref, reconciled_earnings | Applied, Accepted, Rejected, Assigned, Reconciled | External system | Sensitive | STATED | Docket p. 2, p. 3, p. 5, p. 8 | One-way apply; earnings from external fulfilment system. |
| ENT-21 | Gig Rating and List Entry | id, organisation_id, gig_worker_id, list_type, rating_score, gig_assignment_id | Active, Removed | User entry | Internal | STATED | Docket p. 2, p. 3, p. 8 | Favourites, blacklists, completed gig ratings. |
| ENT-22 | Licence and Seat Allocation | id, organisation_id, max_users, max_devices_per_user, assigned_user_id | Active, Released, Expired | User entry | Internal | STATED | Docket p. 3, p. 4 RG9, p. 9 | Positive-integer CHECK constraints. |
| ENT-23 | Registered Device and Session | id, user_id, device_identifier, started_at, last_activity_at, ended_at, status_code | Active, Expired, Revoked | Calculated | Personal | STATED | Docket p. 3, p. 4 RG9, p. 9 | Enforces login device limit. |
| ENT-24 | Sourcing Request and Outreach Batch | id, job_requirement_id, consultant_or_recruiter_id, decision_status, recipient_id | Requested, Accepted, Declined, Dispatched | User entry | Internal | STATED | Docket p. 2, p. 3, p. 6, p. 9 | Consultant requests restricted to consultant-open jobs. |
| ENT-25 | Subscription Plan and Period | id, plan_code, licence_id, period_start, period_end, entitlements_ref | Active, Renewed, Cancelled | User entry | Internal | STATED | Docket p. 3, p. 4 RG10, p. 9 | Non-overlapping periods per licence. |
| ENT-26 | Payment Order, Invoice, and Refund | id, subscription_or_wallet_ref, gateway_ref, amount, currency_code, status_code | Pending, Paid, Refunded, Failed | External system | Sensitive | STATED | Docket p. 3, p. 4, p. 5, p. 9 | No raw card/bank numbers stored. |
| ENT-27 | Wallet Ledger Entry | id, wallet_id, entry_type, amount, currency_code, reference_entry_id, occurred_at | Appended | Calculated | Sensitive | STATED | Docket p. 3, p. 4 RG10, p. 9 | Append-only financial ledger. |
| ENT-28 | Profile View and Download Event | id, actor_user_id, candidate_profile_id, event_type, ledger_entry_id, occurred_at | Appended | Calculated | Personal | STATED | Docket p. 3, p. 4 RG10, p. 6, p. 9 | Append-only history; download links credit deduction. |
| ENT-29 | Notification Preference, Delivery, and Community Post | id, user_id, channel_code, delivery_status, post_body, ticket_status | Queued, Sent, Failed, Open, Closed | User entry | Personal | STATED | Docket p. 2, p. 3, p. 5, p. 10 | High-volume delivery write path; Tier 2 community/tickets. |
| ENT-30 | Analytical Dimension and Fact Mart | id, dimension_key, fact_metric, aggregate_period, refreshed_at | Refreshed | Calculated | Internal | CONFLICTING | Docket p. 4 RG8, p. 6, p. 10 | Depends on missing Section 8 KPIs. See GAP-01. |

#### Relationships (F5.3)

| From | Relationship | To | Source |
| --- | --- | --- | --- |
| ENT-03 | One to one | ENT-04 | Docket p. 3, p. 10 B53 |
| ENT-03 | Many to many | ENT-05 | Docket p. 8 B27 |
| ENT-03 | One to many | ENT-06 | Docket p. 10 B53 |
| ENT-03 | One to many | ENT-07 | Docket p. 10 B53 |
| ENT-03 | One to many | ENT-08 | Docket p. 10 B53 |
| ENT-03 | One to one | ENT-09 | Docket p. 3, p. 6 |
| ENT-03 | One to one | ENT-18 | Docket p. 2, p. 3 |
| ENT-09 | One to many | ENT-10 | Docket p. 3, p. 6 |
| ENT-09 | One to many | ENT-11 | Docket p. 3, p. 6 |
| ENT-09 | One to many | ENT-12 | Docket p. 3, p. 6 |
| ENT-13 | One to many | ENT-14 | Docket p. 8 B28 |
| ENT-13 | One to many | ENT-15 | Docket p. 3, p. 6 |
| ENT-15 | One to many | ENT-16 | Docket p. 2, p. 6 |
| ENT-15 | One to many | ENT-17 | Docket p. 3, p. 6 |
| ENT-09 | One to many | ENT-17 | Docket p. 3, p. 6 |
| ENT-13 | One to many | ENT-19 | Docket p. 2, p. 8 |
| ENT-19 | One to many | ENT-20 | Docket p. 8 B29 |
| ENT-18 | One to many | ENT-20 | Docket p. 8 B29 |
| ENT-18 | One to many | ENT-21 | Docket p. 2, p. 8 |
| ENT-13 | One to many | ENT-22 | Docket p. 9 B39 |
| ENT-03 | One to many | ENT-23 | Docket p. 9 B39 |
| ENT-15 | One to many | ENT-24 | Docket p. 9 B40 |
| ENT-22 | One to many | ENT-25 | Docket p. 9 B41 |
| ENT-25 | One to many | ENT-26 | Docket p. 9 B41 |
| ENT-26 | One to many | ENT-27 | Docket p. 4, p. 9 B41 |
| ENT-27 | One to one | ENT-28 | Docket p. 4 RG10 |
| ENT-03 | One to many | ENT-29 | Docket p. 10 B51 |
| ENT-01 | One to many | ENT-02 | Docket p. 4 RG7 |
| ENT-17 | Many to many | ENT-30 | Docket p. 10 B52 |

---

## 4. Non-functional requirements

### 4.1 Scalability (N1)

| ID | Sub-parameter | Target and unit | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SCA-01 | N1.1 Total users | 10 million candidate profiles (full scale); 1 million candidate profiles (laptop seed) | Whole system | STATED | Docket p. 2, p. 5 | Non-candidate actor counts NOT STATED. |
| NFR-SCA-02 | N1.2 Peak users | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-08. |
| NFR-SCA-03 | N1.3 Data volume | Full scale: 10M candidate profiles, 1M job requirements, 100M applications. Laptop seed: 1M / 100,000 / 5M | Whole system | STATED | Docket p. 5 | Extrapolation required from measured laptop seed. |
| NFR-SCA-04 | N1.4 Growth | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-09. |
| NFR-SCA-05 | N1.5 Response time | NOT STATED | Whole system | NOT STATED | Docket p. 11 B70 | References missing Section 10 for method/targets. See GAP-02. |
| NFR-SCA-06 | N1.6 Availability | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-11. |

### 4.2 Compliance (N2)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-CMP-01 | N2.1 Law or standard | NOT STATED | Whole system | NOT STATED | Docket (absent) | No specific external statute named. See GAP-12. |
| NFR-CMP-02 | N2.2 Obligation | Mandatory compliance with Docket Rule Groups 1–10 and sensitive-data classification tagging | Whole system | STATED | Docket p. 4 | Undocumented deviation scored as defect. |
| NFR-CMP-03 | N2.3 Consent | Consent records must be modelled per user; withdrawal mechanism and purpose catalogue NOT STATED | SUB-01 | STATED | Docket p. 3, p. 6, p. 10 | Withdrawal workflow missing; see GAP-13. |
| NFR-CMP-04 | N2.4 Data retention | Retention rules for candidate data (deletion on request and inactivity) must be defined per entity; exact months/years NOT STATED | MOD-02 | INFERRED | Docket p. 4 RG4 | Implemented in schema or scheduled process; see GAP-14. |
| NFR-CMP-05 | N2.5 Data location | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-15. |
| NFR-CMP-06 | N2.6 Audit evidence | Append-only audit trail, completed rule compliance table, backup/restore log, security design note, and panel defence | Whole system | STATED | Docket p. 4, p. 11 | Required Gate 2 deliverables. |

### 4.3 Security (N3)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SEC-01 | N3.1 Sign-in | Password (with password hashing); one-time code, SSO, and MFA NOT STATED | Whole system | INFERRED | Docket p. 3, p. 11 B78 | Derived from "password hashing" and credential entity. |
| NFR-SEC-02 | N3.2 Access control | By role (enforced in database or access layer, not only UI) | Whole system | STATED | Docket p. 2, p. 11 B78 | Employer sub-roles excluded for v1. |
| NFR-SEC-03 | N3.3 Encryption | Sensitive-class columns require encryption, tokenisation, or masking; in-transit vs at-rest mandate NOT STATED | Whole system | INFERRED | Docket p. 4 RG6, p. 11 B75–B77 | See GAP-16. |
| NFR-SEC-04 | N3.4 Audit log | Every sensitive action, device/session revocation, and device-limit breach recorded in append-only trail | SUB-01 | STATED | Docket p. 2, p. 4 RG4, RG9 | Application users cannot update or delete. |
| NFR-SEC-05 | N3.5 Threat protection | Schema threat model with controls (RBAC, audit, password hashing, session controls) and per-module access tests | Whole system | STATED | Docket p. 11 B78–B79 | Penetration testing tool/scope NOT STATED. |
| NFR-SEC-06 | N3.6 Backup and recovery | Backup and restore of seeded database measured against RTO in Section 10 (RPO and RTO values absent because Section 10 is missing) | Whole system | CONFLICTING | Docket p. 11 B80 | See GAP-02, GAP-17. |

### 4.4 User experience (N4)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-UX-01 | N4.1 Devices | Multi-device session tracking implies support across multiple user devices; Web/Mobile/Tablet split NOT STATED | MOD-07 | INFERRED | Docket p. 3, p. 4 RG9 | UI build itself is out of scope for hackathon. |
| NFR-UX-02 | N4.2 Accessibility | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-18. |
| NFR-UX-03 | N4.3 Languages | Multilingual UI data support in UTF-8 end to end with keyed translations and default fallback; language list NOT STATED | MOD-01 | STATED | Docket p. 2, p. 4 RG7 | See GAP-19. |
| NFR-UX-04 | N4.4 Ease of use | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-20. |
| NFR-UX-05 | N4.5 Notifications | Job alerts and event notifications via email, SMS, and messaging app providers with stored delivery status | MOD-10 | STATED | Docket p. 2, p. 3, p. 5 | Message bodies not stored longer than needed for audit. |
| NFR-UX-06 | N4.6 Error help | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-21. |

### 4.5 Multi-tenancy (N5)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-MT-01 | N5.1 Tenancy needed | Yes | Whole system | INFERRED | Docket p. 2, p. 3, p. 6 | Multiple employer/client organisations with isolated recruiter access and licences. |
| NFR-MT-02 | N5.2 Tenant | Employer / client organisation (account) | MOD-05 | INFERRED | Docket p. 2, p. 3, p. 6 | Supports organisation hierarchy. |
| NFR-MT-03 | N5.3 Data separation | NOT STATED | Whole system | NOT STATED | Docket (absent) | Shared tables vs separate schemas vs separate DBs not mandated. See GAP-22. |
| NFR-MT-04 | N5.4 Tenant settings | NOT STATED | Whole system | NOT STATED | Docket (absent) | See GAP-22. |
| NFR-MT-05 | N5.5 Tenant administrator | Account Admin manages account profile, status, mapped recruiters, and licence seat allocations | MOD-05 | STATED | Docket p. 2, p. 3, p. 6 | Scoped to owning account. |
| NFR-MT-06 | N5.6 Tenant limits | Positive-integer max users per licence and max devices per user enforced by DB constraints | MOD-07 | STATED | Docket p. 4 RG9 | Storage/API usage caps NOT STATED. |

---

## 5. Links

#### Feature links

| Feature | Business requirement it meets | Business rules that control it | Entities it uses |
| --- | --- | --- | --- |
| FEA-01 | BRQ-01, BRQ-07 | BR-14, BR-16 | ENT-01 |
| FEA-02 | BRQ-07 | BR-14, BR-16 | ENT-01, ENT-02 |
| FEA-03 | BRQ-01, BRQ-08 | BR-04, BR-14, BR-15 | ENT-03, ENT-04, ENT-09 |
| FEA-04 | BRQ-01, BRQ-08 | BR-14, BR-15 | ENT-09, ENT-10 |
| FEA-05 | BRQ-01 | BR-14, BR-15 | ENT-09, ENT-12 |
| FEA-06 | BRQ-01, BRQ-08 | BR-14, BR-15 | ENT-09, ENT-11 |
| FEA-07 | BRQ-04, BRQ-06 | BR-05, BR-13 | ENT-09, ENT-28 |
| FEA-08 | BRQ-01, BRQ-02 | BR-03, BR-14 | ENT-09, ENT-15, ENT-17 |
| FEA-09 | BRQ-01, BRQ-02 | BR-01, BR-02, BR-14 | ENT-13, ENT-15 |
| FEA-10 | BRQ-01 | BR-14, BR-15 | ENT-15, ENT-16 |
| FEA-11 | BRQ-01, BRQ-02 | BR-01, BR-03, BR-16 | ENT-09, ENT-15, ENT-17 |
| FEA-12 | BRQ-01 | BR-01, BR-03 | ENT-09, ENT-15, ENT-24 |
| FEA-13 | BRQ-04 | BR-01, BR-05 | ENT-03, ENT-05 |
| FEA-14 | BRQ-04 | BR-05, BR-15 | ENT-03, ENT-06 |
| FEA-15 | BRQ-04, BRQ-06 | BR-05 | ENT-08 |
| FEA-16 | BRQ-04, BRQ-08 | BR-03, BR-05 | ENT-03, ENT-07, ENT-09 |
| FEA-17 | BRQ-01, BRQ-08 | BR-14, BR-15 | ENT-13 |
| FEA-18 | BRQ-01 | BR-14, BR-15 | ENT-03, ENT-13 |
| FEA-19 | BRQ-04 | BR-01, BR-14 | ENT-13, ENT-14 |
| FEA-20 | BRQ-03, BRQ-08 | BR-14, BR-15 | ENT-03, ENT-18 |
| FEA-21 | BRQ-03, BRQ-08 | BR-06, BR-07 | ENT-18, ENT-19, ENT-20 |
| FEA-22 | BRQ-03 | BR-06, BR-15 | ENT-18, ENT-20, ENT-21 |
| FEA-23 | BRQ-03 | BR-08 | ENT-20 |
| FEA-24 | BRQ-05, BRQ-08 | BR-09, BR-12 | ENT-13, ENT-22 |
| FEA-25 | BRQ-04, BRQ-05, BRQ-08 | BR-05, BR-10 | ENT-03, ENT-22, ENT-23 |
| FEA-26 | BRQ-04, BRQ-08 | BR-02, BR-05 | ENT-15, ENT-24 |
| FEA-27 | BRQ-01, BRQ-08 | BR-03, BR-04 | ENT-09, ENT-24 |
| FEA-28 | BRQ-05, BRQ-06 | BR-09, BR-12 | ENT-22, ENT-25 |
| FEA-29 | BRQ-06 | BR-11, BR-14 | ENT-25, ENT-26 |
| FEA-30 | BRQ-06 | BR-11 | ENT-26, ENT-27 |
| FEA-31 | BRQ-06, BRQ-08 | BR-05, BR-13 | ENT-09, ENT-27, ENT-28 |
| FEA-32 | BRQ-07, BRQ-08 | BR-16 | ENT-03, ENT-29 |
| FEA-33 | BRQ-01 | BR-14, BR-15 | ENT-03, ENT-29 |
| FEA-34 | BRQ-01 | BR-16 | ENT-03, ENT-29 |
| FEA-35 | BRQ-01, BRQ-02 | BR-14 | ENT-17, ENT-30 |
| FEA-36 | BRQ-08 | BR-14, BR-15 | ENT-01, ENT-30 |

#### Compliance obligation links

| Obligation | Entities covered |
| --- | --- |
| NFR-CMP-02 | ENT-01, ENT-02, ENT-03, ENT-04, ENT-05, ENT-06, ENT-07, ENT-08, ENT-09, ENT-10, ENT-11, ENT-12, ENT-13, ENT-14, ENT-15, ENT-16, ENT-17, ENT-18, ENT-19, ENT-20, ENT-21, ENT-22, ENT-23, ENT-24, ENT-25, ENT-26, ENT-27, ENT-28, ENT-29, ENT-30 |
| NFR-CMP-03 | ENT-03, ENT-06 |
| NFR-CMP-04 | ENT-03, ENT-09, ENT-10, ENT-11, ENT-12, ENT-17, ENT-18, ENT-28, ENT-29 |
| NFR-CMP-06 | ENT-08, ENT-26, ENT-27, ENT-28 |

---

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| GAP-01 | CONFLICTING / missing referenced Section 8 (KPIs) | MOD-11, FEA-35, FR-35, ENT-30 | Where is Docket Section 8 defining KPIs for the Analytics layer and reporting marts? | Northbridge Workforce Systems | NOT STATED |
| GAP-02 | CONFLICTING / missing referenced Section 10 (latency method & RTO) | NFR-SCA-05, NFR-SEC-06 | Where is Docket Section 10 specifying query latency targets (p50/p95/p99) and RTO? | Northbridge Workforce Systems | NOT STATED |
| GAP-03 | NOT STATED / missing referenced Section 12 (laptop seed note) | Docket p. 2 Out of Scope | Where is Docket Section 12 referenced for laptop-scale loading constraints? | Northbridge Workforce Systems | NOT STATED |
| GAP-04 | CONFLICTING module phase/owner (Gig marketplace) | MOD-06 (p. 6 vs p. 8 vs p. 11) | Is Gig marketplace built in Phase 2 (Member C) or Phase 3, and who seeds it (Member A vs C)? | Hackathon Lead / Team | NOT STATED |
| GAP-05 | CONFLICTING module owner (Licences, Sourcing, Subscriptions) | MOD-07, MOD-08, MOD-09 (p. 6 vs p. 9 vs p. 11) | Confirm final owner mapping for design vs seeding (Member A/B/C vs single Member B). | Hackathon Lead / Team | NOT STATED |
| GAP-06 | CONFLICTING module phase/owner (Notifications & Analytics) | MOD-10, MOD-11 (p. 6 vs p. 10 vs p. 11) | Are Notifications and Analytics individual Phase 3 modules or Team Phase 4 modules? | Hackathon Lead / Team | NOT STATED |
| GAP-07 | CONFLICTING priority (Support tickets & FAQs) | FEA-34, FR-34, WF-10 (p. 2 vs p. 3) | Are Support tickets and FAQs mandatory Core Workflows or optional/Tier 2 domains? | Product Owner | NOT STATED |
| GAP-08 | NOT STATED peak concurrent users | NFR-SCA-02 | What is the expected peak concurrent user count across web/API traffic? | Northbridge Workforce Systems | NOT STATED |
| GAP-09 | NOT STATED annual data growth rate | NFR-SCA-04 | What annual % growth should the 10M extrapolation model assume? | Northbridge Workforce Systems | NOT STATED |
| GAP-10 | NOT STATED granular TPO permissions | ACT-09, ROL-09 | Which exact features and campus boundaries can a Placement Officer (TPO) access/edit? | Product Owner | NOT STATED |
| GAP-11 | NOT STATED monthly availability % SLA | NFR-SCA-06 | What uptime % target (per month) must Talentra support? | Northbridge Workforce Systems | NOT STATED |
| GAP-12 | NOT STATED applicable law or regulation | NFR-CMP-01 | Which privacy/labour regulations (e.g., jurisdiction-specific statutes) govern Talentra? | Legal / Compliance | NOT STATED |
| GAP-13 | NOT STATED consent purpose catalogue & withdrawal flow | NFR-CMP-03, ENT-06 | Which consent purposes are required and how is consent withdrawn/propagated? | Legal / Compliance | NOT STATED |
| GAP-14 | NOT STATED candidate data retention durations | NFR-CMP-04 | After how many months/years of inactivity or deletion request is each entity purged/anonymised? | Legal / Compliance | NOT STATED |
| GAP-15 | NOT STATED data residency / region | NFR-CMP-05 | In which country or region must production candidate and payment data stay? | Legal / Compliance | NOT STATED |
| GAP-16 | NOT STATED encryption-in-transit vs at-rest specifics | NFR-SEC-03 | Which encryption algorithms/key management and TLS/at-rest policies apply to Sensitive columns? | Security Lead | NOT STATED |
| GAP-17 | NOT STATED RPO (maximum acceptable data loss hours) | NFR-SEC-06 | What RPO target accompanies the unstated RTO target? | Platform Engineering | NOT STATED |
| GAP-18 | NOT STATED accessibility target (WCAG level) | NFR-UX-02 | Is WCAG A, AA, or AAA required for the future UI layer? | Product Owner | NOT STATED |
| GAP-19 | NOT STATED supported UI language list | NFR-UX-03 | Which exact UI languages and default fallback language must be seeded? | Product Owner | NOT STATED |
| GAP-20 | NOT STATED ease-of-use metric | NFR-UX-04 | Are there click/second targets for core tasks (profile creation, apply, post job)? | Product Owner | NOT STATED |
| GAP-21 | NOT STATED error help / user-facing message policy | NFR-UX-06 | What error-message structure and remediation text should users receive on failure? | Product Owner | NOT STATED |
| GAP-22 | NOT STATED multi-tenancy separation strategy & org settings | NFR-MT-03, NFR-MT-04 | Must tenants use shared tables (row-level scoping), separate schemas, or separate DBs, and what settings can tenants customise? | Architecture Lead | NOT STATED |
| GAP-23 | NOT STATED competitor gap: IT skill versions / years / last used | ENT-09 (`competitor_research_notes.md` Sec 1, 4) | Should Talentra add Naukri-style structured IT skill version, years used, and last used fields? | Product Owner | NOT STATED |
| GAP-24 | NOT STATED competitor gap: expected salary & notice period | ENT-09 (`competitor_research_notes.md` Sec 1, 2, 4) | Should candidate preferences explicitly include expected salary and notice period like Naukri/Monster? | Product Owner | NOT STATED |
| GAP-25 | NOT STATED competitor gap: peer endorsements & recommendations | ENT-09 (`competitor_research_notes.md` Sec 3, 4) | Should Talentra add LinkedIn-style skill endorsements and written recommendations? | Product Owner | NOT STATED |
| GAP-26 | NOT STATED competitor gap: company culture / Life tab | ENT-13 (`competitor_research_notes.md` Sec 3, 4) | Should employer profiles include LinkedIn-style culture/Life tab and employee advocacy fields? | Product Owner | NOT STATED |
| GAP-27 | NOT STATED competitor gap: confidential / anonymous resume mode | ENT-09, ENT-10 (`competitor_research_notes.md` Sec 2, 4) | Should privacy settings support Monster-style anonymous/confidential identity masking beyond blocking? | Product Owner | NOT STATED |
| GAP-28 | NOT STATED competitor gap: veteran status / diversity filters & DB engine/gig model choices | ENT-09, Docket p. 1–2 (`competitor_research_notes.md` Sec 2, 4) | Should Talentra support diversity/veteran search filters, and which final choices govern PostgreSQL vs MySQL and shared vs separate gig model? | Architecture Lead / Product Owner | NOT STATED |

---

## 7. Text left out

| Source | What it covers | Why it was left out |
| --- | --- | --- |
| Docket p. 1 | Title page, hackathon duration (2 days), team size (3–5), confidentiality notice | Administrative cover metadata; not a product requirement. |
| Docket p. 2 | Out-of-scope items (building UI, live external integration, loading 10M on laptop, ETL/migration) | Explicit exclusions; noted in scope context only. |
| Docket p. 4 | Empty rule compliance checklist template | Deliverable template for participants, not a functional requirement. |
| Docket p. 5 | Recommended laptop hardware specs (16–32 GB RAM, 8 cores, 512 GB SSD) and participant-decision matrix placeholders | Execution environment instructions, not product behaviour. |
| Docket p. 7–11 | Milestone/backlog scheduling tables (B1–B82) | Project delivery plan; only requirement-bearing constraints and ownership conflicts were extracted. |
| Docket p. 12 | Closing encouragement note ("Good luck") | Not a requirement. |

---

## 8. Words and short forms

| Term | Meaning in this project |
| --- | --- |
| DDD | Data-Driven Development lifecycle methodology used to structure project phases and deliverables. |
| OSG | Output Schema Graph — the structured template (Sections 1–9) defining required requirement and feature elements. |
| TPO | Placement Officer role participating in campus and fresher hiring workflows. |
| Gig | Short-duration, project-based work request with start/end windows, fixed or rate pricing, and one-way worker bidding. |
| RG1–RG10 | Ten mandatory Rule Groups in Docket Section 5 governing naming, keys, domains, audit, nullability, sensitivity, multilingual data, physical objects, licensing/devices, and money/history. |
| E.164 | International telephone number formatting standard stored with country code and separate country field. |
| UTF-8 | Character encoding required end to end for all text columns to support multilingual content. |
| Resdex | Naukri.com's searchable candidate resume database referenced in competitor benchmarking. |
| RTO / RPO | Recovery Time Objective / Recovery Point Objective (maximum acceptable downtime / data loss). |
| Tier 1 / 2 / 3 | Docket Section 4 domain priority tiers: Tier 1 mandatory, Tier 2 expected (or justify omission), Tier 3 optional stretch. |

---

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-12-31 | First version (Trial Run 3 on exact unchanged mentor reference OSG) | 203 requirement items (176 STATED, 14 INFERRED, 13 CONFLICTING) and 28 open gaps added | Stage 1 · Phase 3 (Feature Discovery) Prompt 2 execution with competitor research enrichment | Gemini Helium (Medium), mentor_p3_trial_3 |
