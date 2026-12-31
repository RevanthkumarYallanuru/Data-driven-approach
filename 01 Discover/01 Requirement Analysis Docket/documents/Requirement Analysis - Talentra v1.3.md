# Requirement analysis: Talentra

## 1. Document details

| Detail | Value |
| --- | --- |
| Project | Talentra |
| Source document | Talentra-Database-Design-Hackathon-Docket.pdf, NOT STATED, NOT STATED |
| OSG version used | Dec 29, 2026 (@TGL) |
| Prepared by | Gemini Helium (Medium), final_v1.3 (Round 4 polish) |
| Reviewed by | NOT REVIEWED |
| Document version | 1.3 (PROVISIONAL) |

## 2. Requirement in numbers

Talentra is a job search, staffing, and demand management platform featuring gig and project-based work as its primary revenue category alongside general staffing, professional staffing, permanent full-time, apprentice, campus and fresher, consultant marketplace, and managed remote workforce hiring. It serves candidates, gig workers, employers, recruiters, consultants, placement officers (TPOs), and administrators, targeting transactional workflows and analytics at a full scale of 10 million candidate profiles, 1 million job requirements, and 100 million applications. The biggest gaps are missing numeric non-functional targets (total users, peak concurrent users, response time, availability, growth, retention durations, and RTO/RPO), absent referenced sections (Sections 8, 10, and 12), unstated actor goals/entity stages/workflow step exceptions, and internal phase/owner/tier conflicts across Sections 2, 4, and 7.

| ID | Count | Number |
| --- | --- | --- |
| Q1 | Modules | 11 |
| Q2 | Sub-modules | 0 |
| Q3 | Features | 29 |
| Q4 | Functional requirements | 35 |
| Q5 | Stakeholders | 8 |
| Q6 | Actors | 20 |
| Q7 | Roles | 10 |
| Q8 | Workflows | 11 |
| Q9 | Business requirements | 6 |
| Q10 | Business rules | 47 |
| Q11 | Data entities | 50 |
| Q12 | Non-functional requirements (Q13 to Q17 added) | 15 |
| Q13 | Scalability requirements | 1 |
| Q14 | Compliance requirements | 3 |
| Q15 | Security requirements | 5 |
| Q16 | User experience requirements | 2 |
| Q17 | Multi-tenancy requirements | 4 |
| Q18 | Laws and standards | 0 |
| Q19 | Total items (Q1 to Q12 added) | 242 |
| Q20 | Items STATED | 197 |
| Q21 | Items INFERRED | 16 |
| Q22 | Items CONFLICTING | 29 |
| Q23 | Open gaps | 51 |

## 3. Functional requirements

### 3.1 Modules and features (F1)

**Modules and sub-modules (F1.1, F1.2)**

| ID | Name | Belongs to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| MOD-01 | Master data | Whole system | CONFLICTING | p.6 (Sec 7), p.7 (Phase 1 B3) | p.6 lists Master data as Common (Phase 1); p.7 B3 assigns only Profile and Jobs and Applications as common modules. |
| MOD-02 | Profile | Whole system | CONFLICTING | p.6 (Sec 7), p.7 (Phase 1) | Common module owned by Team. Referral tracking vs MOD-10 referral events conflict (GAP-43). |
| MOD-03 | Jobs and Applications | Whole system | CONFLICTING | p.3 (Sec 4 Tier 1), p.6 (Sec 7), p.7 (Phase 1) | Common module owned by Team. Consultant openness dual ownership vs MOD-08 (p.3 Tier 1 vs p.6; see GAP-51). |
| MOD-04 | Administration | Whole system | CONFLICTING | p.6 (Sec 7), p.8 (Phase 2), p.10 (Phase 4 B50) | p.6 assigns credentials, consent records, identity sessions, audit trail, and blocking lists to Administration (Phase 2, Member A); p.10 B50 assigns them to Phase 4 Shared Team Items (Team). |
| MOD-05 | Organisation and account | Whole system | CONFLICTING | p.6 (Sec 7), p.8 (Phase 2), p.11 (Phase 5) | Individual module (Phase 2, Member B). Phase 5 reassigns to Member A (GAP-44). |
| MOD-06 | Gig marketplace | Whole system | CONFLICTING | p.6 (Sec 7), p.8 (Phase 2), p.11 (Phase 5) | p.6 lists Gig marketplace as Individual (Phase 3), Member C; p.8 lists it under Phase 2, Member C. Phase 5 reassigns to Member A (GAP-44). |
| MOD-07 | Licences, seats, devices and sessions | Whole system | CONFLICTING | p.6 (Sec 7), p.9 (Phase 3), p.11 (Phase 5) | Individual module (Phase 3). Owner is "Assigned member" on p.6, Member A on p.9, and Member B in Phase 5 (GAP-44). |
| MOD-08 | Sourcing and consultant requests | Whole system | STATED | p.6 (Sec 7), p.9 (Phase 3) | Individual module (Phase 3). Owner is "Assigned member" on p.6 and Member B on p.9. Consultant openness dual ownership vs MOD-03 (p.3 Tier 1 vs p.6; see GAP-51). |
| MOD-09 | Subscriptions, wallet, payments and download history | Whole system | CONFLICTING | p.6 (Sec 7), p.9 (Phase 3), p.11 (Phase 5) | Individual module (Phase 3). Owner is "Assigned member" on p.6, Member C on p.9, and Member B in Phase 5 (GAP-44). |
| MOD-10 | Notifications, preferences and community | Whole system | CONFLICTING | p.6 (Sec 7), p.10 (Phase 4), p.11 (Phase 5) | p.6 lists it as Individual (Phase 3), Assigned member; p.10 lists it under Phase 4, Team; Phase 5 assigns Member C (GAP-44). Note referral events vs MOD-02 (GAP-43). |
| MOD-11 | Analytics layer and reporting marts | Whole system | CONFLICTING | p.6 (Sec 7), p.10 (Phase 4), p.11 (Phase 5) | p.6 lists it as Individual (Phase 3), Assigned member; p.10 lists it under Phase 4, Team; Phase 5 assigns Member C (GAP-44). |
| SUB-01 | NOT APPLICABLE | NOT APPLICABLE | NOT APPLICABLE | p.6 (Sec 7) | Source defines 11 modules only; no sub-module hierarchy is defined. Not counted in Q2. |

**Features (F1.3)**

| ID | Feature | Module | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| FEA-01 | Manage reference and master lookup data | MOD-01 | STATED | p.3 (Sec 4), p.6 (Sec 7) | Covers cities, states, countries, skills, qualifications, industries, job roles, employment/work types, languages, and enumerations. |
| FEA-02 | Manage multilingual UI translation keys | MOD-01 | STATED | p.4 (Sec 5 RG3, RG7), p.6 (Sec 7) | Keyed translation table with fallback to default language. |
| FEA-03 | Manage candidate profile, education, experience, skills, languages, and projects | MOD-02 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Core candidate profile data. |
| FEA-04 | Create and manage resume versions and templates | MOD-02 | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Listed as a core workflow ("resume creation") on p.2, but classified as Tier 2 expected (omission justifiable) on p.3 (see GAP-39). |
| FEA-05 | Take candidate self-assessments and record scores | MOD-02 | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2) | Listed as a core workflow the database must support on p.2, but classified as Tier 2 expected (omission justifiable) on p.3. |
| FEA-06 | Track course enrolments, profile completion score, view history, candidate activity log (login, profile update, resume download), employer/recruiter shortlist and bookmark history, and referral tracking | MOD-02 | CONFLICTING | p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Tier 2 expected domains assigned to Profile module (p.6); shortlist and bookmark history belong to employers and recruiters (p.3 Sec 4 Tier 2). Conflicts with MOD-10 referral events under single-owner rule (see GAP-43). |
| FEA-07 | Post and manage job requirements and screening questionnaires | MOD-03 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Includes positions, publish state, job categories in scope, and consultant openness flag. |
| FEA-08 | Search jobs and maintain candidate job search and application history | MOD-03 | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Job search and application are core workflows on p.2; candidate job search and application history are Tier 2 expected on p.3 (see GAP-42). |
| FEA-09 | Submit job applications and track status pipeline | MOD-03 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Stages: applied, shortlisted, interviewed, offered, joined, rejected. |
| FEA-10 | Manage user registration, login credentials, roles, permissions, and consent records | MOD-04 | STATED | p.2 (Sec 2, 3), p.3 (Sec 4), p.6 (Sec 7) | Covers identity and access foundation. |
| FEA-11 | Record immutable audit trail of sensitive actions and system errors | MOD-04 | STATED | p.2 (Sec 3), p.3 (Sec 4), p.4 (Sec 5 RG4), p.6 (Sec 7) | Append-only audit trail and system error logging. |
| FEA-12 | Block users and companies from visibility | MOD-04 | CONFLICTING | p.2 (Sec 2, 3), p.3 (Sec 4 Tier 2) | Listed as a core workflow and mandatory access rule on p.2, but classified as Tier 2 expected (omission justifiable) on p.3. |
| FEA-13 | Register, verify, and manage employer/client organisations, locations, hierarchy, and mapped recruiters | MOD-05 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Includes tax/registration identifiers, verification status, and account administrators. |
| FEA-14 | Post gig requests with start/end windows and fixed or rate-based pricing | MOD-06 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Short-duration, project-based requests. |
| FEA-15 | Manage gig worker profiles, availability, service offerings, charge rates, and gig projects | MOD-06 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Separate profile from permanent and temporary candidates. |
| FEA-16 | Apply to gig requests and accept or reject gig applications | MOD-06 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | One-way bidding model. |
| FEA-17 | Manage favourite and blacklisted gig workers | MOD-06 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Requester-maintained lists. |
| FEA-18 | Record gig fulfilment handoff references, reconcile status and external earnings, and rate completed gigs | MOD-06 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.5 (Sec 6), p.6 (Sec 7) | Integration boundary to external gig fulfilment system. |
| FEA-19 | Manage subscription licences, seat allocations, user limits, and device limits | MOD-07 | STATED | p.3 (Sec 4), p.4 (Sec 5 RG9), p.6 (Sec 7) | Tracks max users per licence and max devices per user. |
| FEA-20 | Manage registered devices, active sessions, login history, and session/device revocation | MOD-07 | STATED | p.3 (Sec 4), p.4 (Sec 5 RG9), p.6 (Sec 7) | Enforces device limits at login and logs revocation events. |
| FEA-21 | Submit consultant sourcing requests and record employer acceptance or decline | MOD-08 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Scoped to job requirements open to consultants. |
| FEA-22 | Source candidates, manage shortlists, and execute bulk outreach batches | MOD-08 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | References Jobs and Applications shortlist. |
| FEA-23 | Manage subscription plans, periods, renewals, cancellations, and entitlements | MOD-09 | STATED | p.3 (Sec 4), p.4 (Sec 5 RG10), p.6 (Sec 7) | Non-overlapping subscription periods per licence. |
| FEA-24 | Process wallet recharges, payment orders, invoices, refunds, and credit consumption | MOD-09 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.4 (Sec 5 RG10), p.6 (Sec 7) | Append-only payment and wallet ledgers. |
| FEA-25 | Record candidate profile download history with credit deductions | MOD-09 | STATED | p.3 (Sec 4), p.4 (Sec 5 RG10), p.6 (Sec 7) | Append-only download event history. |
| FEA-26 | Deliver notifications and job alerts and manage user preferences and privacy settings | MOD-10 | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Delivery status, alert preferences, language preference, privacy settings. |
| FEA-27 | Manage community posts, reactions, and social sharing events | MOD-10 | STATED | p.3 (Sec 4 Tier 2), p.5 (Sec 6), p.6 (Sec 7) | Outbound share events only; no external post content stored. |
| FEA-28 | Manage support tickets and FAQs | MOD-10 | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2) | Listed as a core workflow the database must support on p.2, but classified as Tier 2 expected (omission justifiable) on p.3. |
| FEA-29 | Provide analytical star schema, dimensions, facts, and KPI aggregates | MOD-11 | STATED | p.2 (Sec 1), p.6 (Sec 7), p.10 (Phase 4 B49) | Analytical objects prefixed to distinguish from transactional tables; KPIs reference missing Section 8. |

**Functional requirements (F1.4, F1.5, F1.6)**

| ID | Feature | The system shall | Priority | Acceptance criterion | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-01 | FEA-01 | Store reference lookup records for cities, states, countries, skills, qualifications, industries, job roles, employment types, work types, languages, and enumerations with code, display name per UI language, active flag, and sort order. | Must | Every enumeration field resolves to a lookup table entry with no free-text enum values. | STATED | p.3 (Sec 4), p.4 (Sec 5 RG3) | Tier 1 mandatory domain. |
| FR-02 | FEA-02 | Store UI translation strings by key and language with fallback to a default language. | Must | Each row stores a unique (ui_key, language_code) pair with a defined fallback to the default language when a language row is missing; UI display behaviour (keys are never displayed to users, RG3) is out of scope for the database deliverable per p.2 (Sec 1 Scope). | STATED | p.2 (Sec 1 Scope), p.4 (Sec 5 RG3, RG7), p.6 (Sec 7) | UTF-8 end to end. |
| FR-03 | FEA-03 | Store candidate personal details, contact details, education, work experience, skills, languages, and candidate projects with role, duration, and outcome. | Must | A candidate profile can be saved and retrieved with all core attributes in UTF-8 and valid E.164 phone format. | STATED | p.2 (Sec 2), p.3 (Sec 4) | Tier 1 mandatory domain. |
| FR-04 | FEA-04 | Store candidate resume versions and templates linked to the candidate profile. | Must | Multiple resume versions can be created and retrieved for one candidate. | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2) | Core workflow on p.2 vs Tier 2 expected domain on p.3 (see GAP-39). |
| FR-05 | FEA-05 | Store candidate self-assessments and resulting scores. | Must | A completed self-assessment persists a score linked to the candidate profile. | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2) | Priority differs: core workflow on p.2 vs Tier 2 expected domain on p.3. |
| FR-06 | FEA-06 | Record course enrolments, profile completion scores, append-only profile view history, candidate activity log (login, profile update, and resume download events), employer/recruiter shortlist and bookmark history, and referral tracking. | Should | Profile view history rows cannot be updated or deleted and include actor, subject, and UTC timestamp; course enrolments link to the candidate profile; profile completion score persists a numeric score linked to the candidate profile; candidate activity logs capture login, profile update, and resume download events; shortlist/bookmark history records link to employer or recruiter actors; referral tracking records persist linked to the platform (specific attributes such as course enrolment status, referrer, and referred party are INFERRED and not stated in the source). | STATED | p.3 (Sec 4 Tier 2), p.4 (Sec 5 RG10), p.6 (Sec 7) | Tier 2 expected domains. Referral ownership conflicts between MOD-02 (referral tracking) and MOD-10 (referral events) (see GAP-43). |
| FR-07 | FEA-07 | Store job requirements with positions, requirements, publish state, consultant openness flag, and attached questionnaires. | Must | A job requirement can be created with a linked questionnaire and queried by publish state and consultant openness. | STATED | p.2 (Sec 2), p.3 (Sec 4) | Tier 1 mandatory domain. |
| FR-08 | FEA-08 | Support job search across job requirements and store candidate job search and application history. | Must | Searching jobs returns matching published requirements and logs candidate job search history; candidate application history records can be queried per candidate across past applications. | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2) | Core workflow on p.2; search/application history is Tier 2 expected on p.3 (see GAP-42). |
| FR-09 | FEA-09 | Record job applications and track transitions across applied, shortlisted, interviewed, offered, joined, and rejected stages. | Must | Every application has a valid lookup status from the six pipeline stages. | STATED | p.2 (Sec 2), p.3 (Sec 4) | Tier 1 mandatory domain. |
| FR-10 | FEA-10 | Store users, credentials, roles, permissions, and consent records while enforcing role privileges in the database or access layer. | Must | A user without the required role cannot read or modify protected data via database/access layer. | STATED | p.2 (Sec 3), p.3 (Sec 4), p.6 (Sec 7), p.8 (B24, B27), p.11 (B79) | Tier 1 mandatory domain. |
| FR-11 | FEA-11 | Record every sensitive action and system error in append-only audit and error log tables. | Must | Application users have zero UPDATE or DELETE privileges on audit event rows, every sensitive action inserts an audit record with actor and UTC timestamp, and system errors insert records into the error log table. | STATED | p.2 (Sec 3), p.3 (Sec 4), p.4 (Sec 5 RG4) | Tier 1 mandatory domain. |
| FR-12 | FEA-12 | Store blocking entries between candidates and employers, recruiters, or consultants and hide the blocking candidate from any blocked party. | Must | Queries executed by a blocked party return zero rows for the blocking candidate. | CONFLICTING | p.2 (Sec 2, 3), p.3 (Sec 4 Tier 2) | Core workflow and mandatory rule on p.2 vs Tier 2 expected domain on p.3. |
| FR-13 | FEA-13 | Store employer/client organisations, locations, tax/registration identifiers, verification status, account profiles, account administrators, account status, organisation hierarchy, and effective-dated recruiter mappings. | Must | Recruiter queries return zero job requirements belonging to companies outside their active effective-dated mapping, and every employer/client record stores verification status, tax/registration identifiers, and account admin reference. | STATED | p.2 (Sec 2, 3), p.3 (Sec 4), p.8 (B34) | Tier 1 mandatory domain. |
| FR-14 | FEA-14 | Store gig requests with start/end window and fixed or rate-based price using fixed-precision decimal money and currency code. | Must | Database rejects gig requests where end date/time is earlier than start date/time. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.4 (Sec 5 RG3) | Tier 1 mandatory domain. |
| FR-15 | FEA-15 | Store gig worker profiles separately from permanent/temporary candidates with availability, service offerings, charge rates, and gig projects. | Must | A gig worker profile stores availability and rate independently of standard candidate profiles. | STATED | p.2 (Sec 2), p.3 (Sec 4) | Tier 1 mandatory domain. |
| FR-16 | FEA-16 | Store gig applications submitted by gig workers and allow requesters to accept or reject each application with non-overlapping assignment windows per worker. | Must | Database rejects overlapping gig assignment windows for the same gig worker. | STATED | p.2 (Sec 2), p.8 (B35) | One-way bidding rule. |
| FR-17 | FEA-17 | Store requester-maintained favourite and blacklisted gig worker lists. | Must | A requester can add a gig worker to either a favourite list or a blacklist. | STATED | p.2 (Sec 2), p.3 (Sec 4) | Tier 1 mandatory domain. |
| FR-18 | FEA-18 | Store external gig fulfilment handoff references, reconciled assignment status, external earnings references (estimated, total, projected), and requester ratings of completed gigs. | Must | Fulfilment execution is not stored internally; only handoff reference, reconciled status, earnings reference, and rating are stored. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.5 (Sec 6) | External integration boundary. |
| FR-19 | FEA-19 | Store subscription licences with positive-integer maximum user count, positive-integer maximum devices per user, and seat allocations. | Must | Check constraints reject zero or negative values for max users and max devices per user. | STATED | p.3 (Sec 4), p.4 (Sec 5 RG9) | Tier 1 mandatory domain. |
| FR-20 | FEA-20 | Store registered devices, active sessions (with device identifier, start, last activity, end time), login history, and revocation events, enforcing device limits at login. | Must | Login attempts exceeding the licence device limit are blocked and written to the audit trail; expired/revoked sessions do not count. | STATED | p.3 (Sec 4), p.4 (Sec 5 RG9) | Concurrency enforced at DB/transactional level. |
| FR-21 | FEA-21 | Store consultant sourcing requests and employer acceptance or decline decisions, restricting consultants to requirements open to consultants. | Must | Database rejects consultant actions on job requirements not marked open to consultants. | STATED | p.2 (Sec 2, 3), p.3 (Sec 4), p.9 (B46) | Tier 1 mandatory domain. |
| FR-22 | FEA-22 | Store candidate sourcing shortlists and bulk outreach batches with recipient records. | Must | Every sourcing shortlist row links to a job requirement and candidate, and every outreach recipient row links to a valid outreach batch and candidate record. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7), p.9 (B37) | Tier 1 mandatory domain. |
| FR-23 | FEA-23 | Store subscription plans, periods, renewals, cancellations, and entitlements per plan while preventing overlapping subscription periods for the same licence. | Must | Database constraint or exclusion rule rejects overlapping periods on the same licence. | STATED | p.3 (Sec 4), p.4 (Sec 5 RG10) | Tier 1 mandatory domain. |
| FR-24 | FEA-24 | Store payment orders, payment statuses, invoices, refunds, wallet balances, and append-only wallet/payment ledger entries for recharges and credit consumption. | Must | Application users have zero UPDATE or DELETE privileges on wallet/payment ledger rows; every correction inserts a new entry referencing the original entry ID and records payment order status, invoice, or refund reference. | STATED | p.2 (Sec 2), p.3 (Sec 4), p.4 (Sec 5 RG10) | Tier 1 mandatory domain. |
| FR-25 | FEA-25 | Store append-only profile download history identifying actor, candidate profile, UTC timestamp, and applicable credit deduction. | Must | Existing download history rows cannot be updated or deleted. | STATED | p.3 (Sec 4), p.4 (Sec 5 RG10) | Tier 1 mandatory domain. |
| FR-26 | FEA-26 | Store notification preferences, job alert preferences, language preference, privacy settings, and notification delivery status without storing message bodies longer than required for audit. | Must | Delivery status records store metadata without unbounded message body fields (numeric audit body limit awaits GAP-50). | STATED | p.2 (Sec 2), p.3 (Sec 4), p.5 (Sec 6) | Tier 1 mandatory domain. |
| FR-27 | FEA-27 | Store community posts, reactions, and outbound social sharing events without storing external post content. | Should | Community posts and reactions persist linked to user_id, and outbound social share records store share event metadata only with zero external post content fields. | STATED | p.3 (Sec 4 Tier 2), p.5 (Sec 6), p.6 (Sec 7) | Tier 2 expected domain. |
| FR-28 | FEA-28 | Store support tickets and FAQs. | Must | Users can log support tickets and retrieve FAQ entries. | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2) | Core workflow on p.2 vs Tier 2 expected domain on p.3. |
| FR-29 | FEA-29 | Provide an analytics layer with dimensions, facts, and KPI aggregates prefixed to distinguish them from transactional tables. | Must | Testable structural rules: every analytical object carries a consistent naming prefix distinguishing it from transactional tables, every fact table links via foreign key to at least one dimension table, and every aggregate links to its source fact table. Pending gaps: exact prefix string awaits GAP-40 and specific KPI checks await missing Section 8 (GAP-14). | STATED | p.2 (Sec 1), p.4 (Sec 5 RG8), p.6 (Sec 7), p.10 (B49, B52) | Naming prefix string is NOT STATED (see GAP-40); specific KPIs depend on missing Section 8 (see GAP-14). |
| FR-30 | FEA-07 | Support general staffing job requirements covering blue-collar, grey-collar, and semi-white-collar contract roles. | Must | A job requirement can be classified under the general staffing category via a lookup table entry. | STATED | p.2 (Sec 2) | One of 8 job categories in scope. |
| FR-31 | FEA-07 | Support professional staffing job requirements covering white-collar IT and non-IT contract roles. | Must | A job requirement can be classified under the professional staffing category via a lookup table entry. | STATED | p.2 (Sec 2) | One of 8 job categories in scope. |
| FR-32 | FEA-07 | Support permanent full-time job requirements. | Must | A job requirement can be classified under the permanent full-time category via a lookup table entry. | STATED | p.2 (Sec 2) | One of 8 job categories in scope. |
| FR-33 | FEA-07 | Support apprentice hiring job requirements. | Must | A job requirement can be classified under the apprentice hiring category via a lookup table entry. | STATED | p.2 (Sec 2) | One of 8 job categories in scope. |
| FR-34 | FEA-07 | Support campus and fresher hiring job requirements. | Must | A job requirement can be classified under the campus and fresher hiring category via a lookup table entry. | STATED | p.2 (Sec 2) | One of 8 job categories in scope. |
| FR-35 | FEA-07 | Support managed remote workforce requests. | Must | A job requirement can be classified under the managed remote workforce category via a lookup table entry. | STATED | p.2 (Sec 2) | One of 8 job categories in scope. |

### 3.2 Roles and actors (F2)

**Stakeholders (F2.1)**

| ID | Stakeholder | Status | Source | Note |
| --- | --- | --- | --- | --- |
| STK-01 | Northbridge Workforce Systems | STATED | p.1, p.2 (Sec 1) | Operating company and hackathon sponsor. |
| STK-02 | Candidates | STATED | p.2 (Sec 1) | End users seeking jobs. |
| STK-03 | Employers | STATED | p.2 (Sec 1) | Organisations posting job requirements and gig requests. |
| STK-04 | Recruiters | STATED | p.2 (Sec 1) | Staffing/company recruiters sourcing candidates. |
| STK-05 | Consultants | STATED | p.2 (Sec 1) | Freelance recruiters in the consultant marketplace. |
| STK-06 | Placement officers | STATED | p.2 (Sec 1) | Campus/TPO placement stakeholders. |
| STK-07 | Administrators | STATED | p.2 (Sec 1) | Platform and account administrators. |
| STK-08 | Gig workers | INFERRED | p.2 (Sec 2) | Mentioned separately under Gig Work with a distinct profile from permanent/temporary candidates, though omitted from Section 1 stakeholder list (see GAP-49). |

**Actors (F2.2, F2.3, F2.6)**

| ID | Actor | Actor type | Roles held | Goal | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ACT-01 | Super Admin | Person | ROL-01 | NOT STATED | STATED | p.2 (Sec 3) | Exact responsibilities/goals not detailed in source (see GAP-37). |
| ACT-02 | Admin | Person | ROL-02 | NOT STATED | STATED | p.2 (Sec 3) | Exact responsibilities/goals not detailed in source (see GAP-37). |
| ACT-03 | Account Admin | Person | ROL-03 | NOT STATED | STATED | p.2 (Sec 3), p.3 (Sec 4) | Linked to Account and organisation domain; exact goal not stated in source (see GAP-37). |
| ACT-04 | Guest | Person | ROL-04 | NOT STATED | STATED | p.2 (Sec 3) | Exact permissions/goals not detailed in source (see GAP-37). |
| ACT-05 | Candidate | Person | ROL-05 | Register, log in, build profile and resume, self-assess, search and apply for jobs, block parties | STATED | p.2 (Sec 2, 3) | Permanent and temporary candidates only; gig workers have a separate actor entry (ACT-20). |
| ACT-06 | Employer | Person | ROL-06 | Register/verify organisation, post jobs/gigs, manage applications/consultants, recharge wallet, rate gigs | STATED | p.2 (Sec 2, 3) | Also referred to as requester in gig workflows. |
| ACT-07 | Recruiter | Person | ROL-07 | View/act on assigned company job requirements, source candidates, bulk outreach, download profiles | STATED | p.2 (Sec 2, 3) | Cannot register candidates on their behalf. |
| ACT-08 | Consultant | Person | ROL-08 | Request to source and work on job requirements open to consultants | STATED | p.2 (Sec 2, 3) | Freelance recruiter in consultant marketplace. |
| ACT-09 | Placement Officer (TPO) | Person | ROL-09 | NOT STATED | STATED | p.2 (Sec 3) | Exact permissions/goals not detailed in source (see GAP-37). |
| ACT-10 | Payment gateway | External system | NOT APPLICABLE | Process payment transactions and return status/references | STATED | p.5 (Sec 6) | Does not store card or bank data in Talentra. |
| ACT-11 | Identity verification service | External system | NOT APPLICABLE | Perform national identity checks and return verification outcome/token | STATED | p.5 (Sec 6) | No raw identity numbers stored in clear text. |
| ACT-12 | Company registration and tax verification service | External system | NOT APPLICABLE | Verify employer registration and tax identifiers | STATED | p.5 (Sec 6) | Stores verification status and lookup identifiers. |
| ACT-13 | Gig fulfilment system | External system | NOT APPLICABLE | Execute gig fulfilment and provide reconciled status and earnings | STATED | p.2 (Sec 2), p.5 (Sec 6) | Talentra stores handoff reference only. |
| ACT-14 | Legacy job and candidate systems | External system | NOT APPLICABLE | Provide migration and periodic sync data | STATED | p.5 (Sec 6) | Sync direction for each field and conflict rules are participant decisions. |
| ACT-15 | Messaging and notification providers | External system | NOT APPLICABLE | Deliver email, SMS, and messaging app notifications | STATED | p.5 (Sec 6) | Stores delivery status and preferences only. |
| ACT-16 | Social sharing platform | External system | NOT APPLICABLE | Receive outbound share links | STATED | p.5 (Sec 6) | Stores share events only, not external post content. |
| ACT-17 | Mapping and geolocation service | External system | NOT APPLICABLE | Provide optional coordinates and place references | STATED | p.5 (Sec 6) | Optional integration boundary. |
| ACT-18 | Company review and salary data provider | External system | NOT APPLICABLE | Provide reference company review and salary benchmark data | STATED | p.5 (Sec 6) | Reference only with source attribution and refresh date. |
| ACT-19 | Data retention scheduler | Scheduled job | NOT APPLICABLE | Enforce candidate data retention, inactivity cleanup, and deletion-on-request rules | INFERRED | p.4 (Sec 5 RG4) | Source states retention rules are implemented in the schema or in a scheduled process. |
| ACT-20 | Gig worker | Person | ROL-10 | Maintain separate gig worker profile, availability, service offerings, and charge rates; apply to gig requests (one-way) | INFERRED | p.2 (Sec 2), p.3 (Sec 4) | Separate profile from permanent and temporary candidates; omitted from Section 3 actors list; linked to inferred ROL-10 (see GAP-45, GAP-49). |

**Roles (F2.4)**

| ID | Role | Status | Source | Note |
| --- | --- | --- | --- | --- |
| ROL-01 | Super Admin | INFERRED | p.2 (Sec 3) | Source lists Super Admin as an actor; role entry inferred because RBAC is required. |
| ROL-02 | Admin | INFERRED | p.2 (Sec 3) | Source lists Admin as an actor; role entry inferred because RBAC is required. |
| ROL-03 | Account Admin | INFERRED | p.2 (Sec 3) | Source lists Account Admin as an actor; role entry inferred because RBAC is required. |
| ROL-04 | Guest | INFERRED | p.2 (Sec 3) | Source lists Guest as an actor; role entry inferred because RBAC is required. |
| ROL-05 | Candidate | INFERRED | p.2 (Sec 3) | Source lists Candidate as an actor; role entry inferred because RBAC is required. |
| ROL-06 | Employer | INFERRED | p.2 (Sec 3) | Source lists Employer as an actor; role entry inferred because RBAC is required. |
| ROL-07 | Recruiter | INFERRED | p.2 (Sec 3) | Source lists Recruiter as an actor; role entry inferred because RBAC is required. |
| ROL-08 | Consultant | INFERRED | p.2 (Sec 3) | Source lists Consultant as an actor; role entry inferred because RBAC is required. |
| ROL-09 | Placement Officer (TPO) | INFERRED | p.2 (Sec 3) | Source lists Placement Officer (TPO) as an actor; role entry inferred because RBAC is required. |
| ROL-10 | Gig worker | INFERRED | p.2 (Sec 2), p.3 (Sec 4) | Separate profile from permanent/temporary candidates; omitted from Section 3 actors list (see ACT-20, GAP-45, GAP-49). |

**Permissions (F2.5)**

| Role | Feature | Permission | Source |
| --- | --- | --- | --- |
| ROL-01 | FEA-01 | View, Create, Edit, Delete | p.2 (Sec 3) (INFERRED — exact matrix NOT STATED) |
| ROL-01 | FEA-02 | View, Create, Edit, Delete | p.2 (Sec 3) (INFERRED — exact matrix NOT STATED) |
| ROL-01 | FEA-10 | View, Create, Edit, Approve, Delete | p.2 (Sec 3) (INFERRED — exact matrix NOT STATED) |
| ROL-01 | FEA-11 | View | p.2 (Sec 3), p.4 (Sec 5 RG4) (append-only audit log) |
| ROL-01 | FEA-19 | View, Create, Edit, Approve | p.2 (Sec 3), p.4 (Sec 5 RG9) (INFERRED) |
| ROL-01 | FEA-29 | View | p.2 (Sec 3), p.6 (Sec 7) (INFERRED) |
| ROL-02 | FEA-10 | View, Edit, Approve | p.2 (Sec 3) (INFERRED — exact matrix NOT STATED) |
| ROL-02 | FEA-11 | View | p.2 (Sec 3), p.4 (Sec 5 RG4) (INFERRED) |
| ROL-02 | FEA-13 | View, Approve | p.2 (Sec 3), p.3 (Sec 4) (INFERRED) |
| ROL-02 | FEA-28 | View, Create, Edit | p.2 (Sec 2, 3) (INFERRED) |
| ROL-03 | FEA-13 | View, Edit | p.2 (Sec 3), p.3 (Sec 4) (INFERRED) |
| ROL-03 | FEA-19 | View, Edit | p.3 (Sec 4), p.4 (Sec 5 RG9) (INFERRED) |
| ROL-03 | FEA-20 | View, Delete | p.4 (Sec 5 RG9) (revoking devices/sessions, INFERRED) |
| ROL-04 | FEA-08 | View | p.2 (Sec 3) (INFERRED — Guest permissions NOT STATED) |
| ROL-04 | FEA-28 | View | p.2 (Sec 2, 3) (FAQs, INFERRED) |
| ROL-05 | FEA-03 | View, Create, Edit | p.2 (Sec 2) |
| ROL-05 | FEA-04 | View, Create, Edit, Delete | p.2 (Sec 2) (INFERRED delete) |
| ROL-05 | FEA-05 | View, Create | p.2 (Sec 2) |
| ROL-05 | FEA-06 | View, Create | p.3 (Sec 4 Tier 2) (INFERRED — own course enrolments, completion score, activity log, view history) |
| ROL-05 | FEA-08 | View | p.2 (Sec 2) |
| ROL-05 | FEA-09 | View, Create | p.2 (Sec 2) |
| ROL-05 | FEA-12 | View, Create, Delete | p.2 (Sec 2, 3) |
| ROL-05 | FEA-26 | View, Edit | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-05 | FEA-27 | View, Create | p.3 (Sec 4 Tier 2) (INFERRED) |
| ROL-05 | FEA-28 | View, Create | p.2 (Sec 2) |
| ROL-06 | FEA-06 | View, Create | p.3 (Sec 4 Tier 2) (shortlist and bookmark history for employers) |
| ROL-06 | FEA-07 | View, Create, Edit | p.2 (Sec 2) |
| ROL-06 | FEA-09 | View, Edit, Approve | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-06 | FEA-13 | View, Create, Edit | p.2 (Sec 2) |
| ROL-06 | FEA-14 | View, Create, Edit | p.2 (Sec 2) |
| ROL-06 | FEA-16 | View, Approve | p.2 (Sec 2) (accept/reject gig applications) |
| ROL-06 | FEA-17 | View, Create, Edit, Delete | p.2 (Sec 2) |
| ROL-06 | FEA-18 | View, Create | p.2 (Sec 2) (handoff reference & rating) |
| ROL-06 | FEA-21 | View, Approve | p.2 (Sec 2) (accept/decline consultant request) |
| ROL-06 | FEA-22 | View, Create | p.2 (Sec 2) |
| ROL-06 | FEA-23 | View, Create, Edit | p.3 (Sec 4) (INFERRED) |
| ROL-06 | FEA-24 | View, Create | p.2 (Sec 2), p.3 (Sec 4) |
| ROL-06 | FEA-25 | View, Create | p.3 (Sec 4) |
| ROL-06 | FEA-26 | View, Edit | p.3 (Sec 4) |
| ROL-06 | FEA-28 | View, Create | p.2 (Sec 2) |
| ROL-07 | FEA-06 | View, Create | p.3 (Sec 4 Tier 2) (shortlist and bookmark history for recruiters) |
| ROL-07 | FEA-07 | View | p.2 (Sec 3) (assigned company only) |
| ROL-07 | FEA-09 | View, Edit | p.2 (Sec 3) (assigned company only, INFERRED) |
| ROL-07 | FEA-22 | View, Create | p.2 (Sec 2, 3) (assigned company only) |
| ROL-07 | FEA-24 | Create | p.2 (Sec 2) (credit consumption) |
| ROL-07 | FEA-25 | View, Create | p.3 (Sec 4) |
| ROL-08 | FEA-07 | View | p.2 (Sec 3) (open to consultants only) |
| ROL-08 | FEA-21 | View, Create | p.2 (Sec 2, 3) |
| ROL-08 | FEA-22 | View, Create | p.2 (Sec 2, 3) (open to consultants only) |
| ROL-09 | FEA-08 | View | p.2 (Sec 3) (INFERRED — exact TPO permissions NOT STATED) |
| ROL-09 | FEA-09 | View | p.2 (Sec 3) (INFERRED — exact TPO permissions NOT STATED) |
| ROL-10 | FEA-15 | View, Create, Edit | p.2 (Sec 2) (INFERRED — gig worker profile; see ACT-20, GAP-45) |
| ROL-10 | FEA-16 | View, Create | p.2 (Sec 2) (INFERRED — apply to gig, one-way; see ACT-20, GAP-45) |

### 3.3 Workflows (F3)

**Workflows (F3.1, F3.2, F3.6)**

| ID | Workflow | Trigger | End state | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01 | Candidate registration, login, profile building, resume creation, and self-assessment | Candidate starts registration or login | Candidate authenticated with profile, resume version, and self-assessment score saved | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2) | p.2 lists login, resume creation, and self-assessment as core workflow steps; p.3 classifies resume versions and self-assessments as Tier 2 expected domains (see GAP-09, GAP-39). |
| WF-02 | Job search, application, and status tracking | Candidate searches published job requirements | Application created and progressed through hiring pipeline | STATED | p.2 (Sec 2) | Pipeline: applied, shortlisted, interviewed, offered, joined, rejected. |
| WF-03 | Employer registration, verification, and job posting | Employer submits registration details | Organisation verified and job requirement published | STATED | p.2 (Sec 2), p.5 (Sec 6) | Uses external company registration and tax verification; failure/outage handling NOT STATED (see GAP-18, GAP-36). |
| WF-04 | Questionnaire creation for job requirement | Employer creates or edits a job requirement | Screening questionnaire attached to job requirement | STATED | p.2 (Sec 2) | Linked to Jobs and Applications module; failure handling NOT STATED (see GAP-36). |
| WF-05 | Candidate sourcing and bulk outreach | Employer or recruiter initiates candidate sourcing | Candidates shortlisted and outreach batch recorded with recipients | STATED | p.2 (Sec 2), p.9 (B37) | Consumes wallet credits where applicable. |
| WF-06 | Consultant sourcing request and approval | Consultant requests to source for a consultant-open job | Employer accepts or declines the sourcing request | STATED | p.2 (Sec 2, 3) | Restricted to jobs open to consultants. |
| WF-07 | Blocking of users and companies | Candidate blocks an employer, recruiter, or consultant | Blocking entry saved; blocked party cannot view candidate | CONFLICTING | p.2 (Sec 2, 3), p.3 (Sec 4 Tier 2) | Mandatory core workflow/rule on p.2 vs Tier 2 expected domain on p.3. |
| WF-08 | Wallet recharge and credit consumption | Employer initiates wallet recharge or consumes credits | Append-only wallet/payment ledger updated | STATED | p.2 (Sec 2), p.4 (Sec 5 RG10) | Used for postings, profile downloads, and outreach. |
| WF-09 | Notifications and job alerts delivery | Alert trigger or platform event occurs | Notification delivery status recorded via external provider | STATED | p.2 (Sec 2), p.5 (Sec 6) | Respects user notification preferences; outage handling NOT STATED (see GAP-18). |
| WF-10 | Support tickets and FAQs | User views FAQs or submits a support ticket | Support ticket logged in system | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2) | Core workflow on p.2 vs Tier 2 expected domain on p.3; failure handling NOT STATED (see GAP-36). |
| WF-11 | Gig request, application, external fulfilment handoff, and rating | Employer posts a gig request | Gig fulfilled externally, status/earnings reconciled, and requester rates completed gig | STATED | p.2 (Sec 2), p.5 (Sec 6) | One-way bidding; no internal fulfilment. |

**Steps (F3.3, F3.4, F3.5)**

| Step | Action | Actor | Feature | Decision | Exception | Source |
| --- | --- | --- | --- | --- | --- | --- |
| WF-01.1 | Register candidate account and log in with credentials | ACT-05 | FEA-10 | NOT APPLICABLE | Duplicate email rejected by unique constraint | p.2 (Sec 2), p.4 (Sec 5 RG3) |
| WF-01.2 | Build candidate profile and resume version | ACT-05 | FEA-03 | NOT APPLICABLE | Validation failure leaves profile incomplete | p.2 (Sec 2), p.3 (Sec 4) |
| WF-01.3 | Complete self-assessment | ACT-05 | FEA-05 | NOT APPLICABLE | NOT STATED (see GAP-36) | p.2 (Sec 2) |
| WF-02.1 | Search published job requirements | ACT-05 | FEA-08 | NOT APPLICABLE | NOT STATED (see GAP-36) | p.2 (Sec 2) |
| WF-02.2 | Submit job application | ACT-05 | FEA-09 | NOT APPLICABLE | NOT STATED (see GAP-36) | p.2 (Sec 2) |
| WF-02.3 | Advance application through pipeline stages | ACT-06 | FEA-09 | Shortlist / interview / offer / join / reject | Invalid status code rejected by lookup table | p.3 (Sec 4), p.4 (Sec 5 RG3) |
| WF-03.1 | Register employer/client organisation with tax identifiers | ACT-06 | FEA-13 | NOT APPLICABLE | NOT STATED — registration/tax identifier validation failure handling not specified (see GAP-36) | p.2 (Sec 2), p.3 (Sec 4) |
| WF-03.2 | Verify organisation via external registration/tax service | ACT-12 | FEA-13 | Verified vs rejected | External verification outage handling is NOT STATED (participant decision; see GAP-18) | p.5 (Sec 6) |
| WF-03.3 | Post job requirement | ACT-06 | FEA-07 | Published vs unpublished | NOT STATED — job posting rejection/failure handling not specified (see GAP-36) | p.2 (Sec 2), p.3 (Sec 4) |
| WF-04.1 | Attach questionnaire to job requirement | ACT-06 | FEA-07 | NOT APPLICABLE | NOT STATED — questionnaire attachment failure handling not specified (see GAP-36) | p.2 (Sec 2) |
| WF-05.1 | Search and shortlist candidate profiles | ACT-07 | FEA-22 | NOT APPLICABLE | Blocked candidates excluded from results | p.2 (Sec 2, 3) |
| WF-05.2 | Send bulk outreach batch and deduct credits | ACT-07 | FEA-22 | NOT APPLICABLE | NOT STATED (see GAP-36) | p.2 (Sec 2), p.9 (B37) |
| WF-06.1 | Submit request to source for consultant-open job | ACT-08 | FEA-21 | If job is open to consultants proceed; else reject | Access denied if job not open to consultants | p.2 (Sec 2, 3), p.9 (B46) |
| WF-06.2 | Accept or decline consultant sourcing request | ACT-06 | FEA-21 | Accept vs decline | NOT STATED (see GAP-36) | p.2 (Sec 2) |
| WF-07.1 | Create blocking entry for employer, recruiter, or consultant | ACT-05 | FEA-12 | NOT APPLICABLE | NOT STATED (see GAP-36) | p.2 (Sec 2, 3) |
| WF-07.2 | Enforce invisibility of blocking candidate | ACT-07 | FEA-12 | Blocked vs allowed | Blocked party receives no candidate data | p.2 (Sec 3), p.10 (B59) |
| WF-08.1 | Recharge wallet via external payment gateway | ACT-10 | FEA-24 | Payment succeeded vs failed | External outage handling is NOT STATED (participant decision; see GAP-18) | p.2 (Sec 2), p.5 (Sec 6) |
| WF-08.2 | Record credit consumption for posting, download, or outreach | ACT-06 | FEA-24 | NOT APPLICABLE | Failure handling NOT STATED (e.g. insufficient credit balance rejection; see GAP-36). Note: corrections are recorded as a new append-only ledger entry referencing the original (RG10). | p.2 (Sec 2), p.4 (Sec 5 RG10) |
| WF-09.1 | Dispatch notification/job alert via external provider | ACT-15 | FEA-26 | Delivered vs failed | Delivery failure or external messaging provider outage handling is NOT STATED (participant decision; see GAP-18) | p.2 (Sec 2), p.5 (Sec 6) |
| WF-10.1 | Submit support ticket or browse FAQs | ACT-05 | FEA-28 | NOT APPLICABLE | NOT STATED — ticket submission failure or FAQ lookup failure handling not specified (see GAP-36) | p.2 (Sec 2) |
| WF-11.1 | Post gig request with window and fixed or rate-based price | ACT-06 | FEA-14 | NOT APPLICABLE | Invalid date window rejected by check constraint | p.2 (Sec 2), p.4 (Sec 5 RG2) |
| WF-11.2 | Apply to gig request (one-way) | ACT-20 | FEA-16 | NOT APPLICABLE | Overlapping gig windows rejected for same worker | p.2 (Sec 2), p.8 (B35) |
| WF-11.3 | Accept or reject gig application | ACT-06 | FEA-16 | Accept vs reject | NOT STATED (see GAP-36) | p.2 (Sec 2) |
| WF-11.4 | Hand off accepted gig to external fulfilment and reconcile status/earnings | ACT-13 | FEA-18 | NOT APPLICABLE | External outage handling is NOT STATED (participant decision; see GAP-18) | p.2 (Sec 2), p.5 (Sec 6) |
| WF-11.5 | Rate completed gig | ACT-06 | FEA-18 | NOT APPLICABLE | NOT STATED (see GAP-36) | p.2 (Sec 2) |

### 3.4 Business requirements and rules (F4)

**Business requirements (F4.1, F4.2)**

| ID | Business requirement | Success measure | Status | Source | Note |
| --- | --- | --- | --- | --- | --- |
| BRQ-01 | Consolidate legacy systems that hold job requirements, candidate profiles, and applications in inconsistent formats | NOT STATED | STATED | p.2 (Sec 1) | No quantitative migration target stated. |
| BRQ-02 | Provide a single view of the hiring pipeline | NOT STATED | STATED | p.2 (Sec 1) | No quantitative metric stated. |
| BRQ-03 | Improve candidate retention compared to existing channels | NOT STATED | STATED | p.2 (Sec 1) | No retention percentage target stated. |
| BRQ-04 | Support gig and project-based work as the primary revenue category | NOT STATED | STATED | p.2 (Sec 2) | No revenue target stated. |
| BRQ-05 | Support transactional workflows and analytics at full scale | 10 million candidate profiles, 1 million job requirements, 100 million applications | STATED | p.2 (Sec 1), p.5 (Sec 6) | Laptop-scale seed is 1M profiles, 100k jobs, 5M applications. |
| BRQ-06 | Exceed profile data coverage of competitor job platforms in domains that matter to Talentra | Exceed coverage of at least 3 competitors (Naukri, Monster, LinkedIn) | STATED | p.3 (Sec 4) | Competitive coverage benchmark. |

**Business rules (F4.3 to F4.6)**

| ID | Business rule | Condition | Outcome | Rule exception | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BR-01 | Gig request window and pricing | Every gig request | Must carry start/end window and defined price (fixed or rate-based) | NOT APPLICABLE | STATED | p.2 (Sec 2) | Distinct gig rule. |
| BR-02 | One-way gig bidding | Gig application submitted | Gig workers apply; requester accepts or rejects; bids do not flow in both directions | NOT APPLICABLE | STATED | p.2 (Sec 2) | Distinct gig rule. |
| BR-03 | Separate gig worker profile | Worker participates in gig work | Gig worker profile is stored separately from permanent and temporary candidate profiles | NOT APPLICABLE | STATED | p.2 (Sec 2) | Distinct gig rule. |
| BR-04 | External gig fulfilment | Gig application accepted | Fulfilment runs externally; platform stores handoff reference and reconciles status | NOT APPLICABLE | STATED | p.2 (Sec 2), p.5 (Sec 6) | Integration boundary rule. |
| BR-05 | External gig earnings | Estimated, total, or projected gig earnings recorded | Sourced from external fulfilment system as an integration boundary | NOT APPLICABLE | STATED | p.2 (Sec 2), p.5 (Sec 6) | Integration boundary rule. |
| BR-06 | Non-overlapping gig windows | Gig assignments for same gig worker | Gig windows cannot overlap for the same gig worker | NOT APPLICABLE | STATED | p.8 (Phase 2 B35) | Enforced in database. |
| BR-07 | Database/access-layer privilege enforcement | Any access control check | Every privilege must be enforced in the database or access layer, not only in the UI; the design must describe where and how | NOT APPLICABLE | STATED | p.2 (Sec 3) | Security and documentation rule. Merged former BR-49 into BR-07 (ID not reused). |
| BR-08 | Recruiter company scoping | Recruiter reads or acts on job requirements | Recruiter may only see and act on job requirements assigned to their own company | NOT APPLICABLE | STATED | p.2 (Sec 3) | Access rule. |
| BR-09 | Consultant openness scoping | Consultant accesses job requirements | Consultant may only work on job requirements marked open to consultants | NOT APPLICABLE | STATED | p.2 (Sec 3), p.9 (B46) | Access rule. |
| BR-10 | Candidate blocking visibility | Candidate blocks employer, recruiter, or consultant | Blocked party must not see that candidate | NOT APPLICABLE | STATED | p.2 (Sec 3), p.10 (B59) | Access rule. |
| BR-11 | No proxy candidate registration | Recruiter interacts with candidates | Recruiters cannot register candidates on a candidate's behalf; may only contact them | NOT APPLICABLE | STATED | p.2 (Sec 3) | Access rule. |
| BR-12 | Append-only audit trail | Sensitive action occurs | Action is recorded in audit trail; application users cannot update or delete audit records | NOT APPLICABLE | STATED | p.2 (Sec 3), p.4 (Sec 5 RG4) | Audit rule. |
| BR-13 | Positive licence limits | Licence record stored | Maximum users and maximum devices per user must be explicit positive-integer columns with check constraints | NOT APPLICABLE | STATED | p.4 (Sec 5 RG9) | Licensing rule. |
| BR-14 | Active session device limit | User logs in | Active sessions cannot exceed device limit allowed by licence; attempt to exceed is audited | NOT APPLICABLE | STATED | p.4 (Sec 5 RG9) | Licensing/concurrency rule. |
| BR-15 | Excluded session states | Counting active sessions against device limit | Expired or revoked sessions are not counted against the device limit | NOT APPLICABLE | STATED | p.4 (Sec 5 RG9) | Session rule. |
| BR-16 | Append-only money ledgers | Payment or wallet ledger entry created | Ledgers are append-only; corrections are new entries referencing the original | NOT APPLICABLE | STATED | p.4 (Sec 5 RG10) | Financial integrity rule. |
| BR-17 | Non-overlapping subscription periods | Subscription periods for same licence | Periods must not overlap, enforced by constraint or exclusion rule where supported | NOT APPLICABLE | STATED | p.4 (Sec 5 RG10) | Subscription rule. Where the engine lacks exclusion constraint support, use an equivalent constraint/fallback enforcement mechanism. |
| BR-18 | Append-only download and view history | Profile downloaded or viewed | Record is append-only with actor, subject, timestamp, and credit deduction where applicable | NOT APPLICABLE | STATED | p.4 (Sec 5 RG10) | History integrity rule. |
| BR-19 | Valid date range | Any date range stored | End date/time must not be earlier than start date/time | NOT APPLICABLE | STATED | p.4 (Sec 5 RG2, RG3) | Check constraint rule. |
| BR-20 | Valid salary range | Salary minimum and maximum stored | Minimum salary must not exceed maximum salary | NOT APPLICABLE | STATED | p.4 (Sec 5 RG2) | Check constraint rule. |
| BR-21 | Employer sub-roles excluded | Employer organisation role modelling | Separate sub-roles inside an employer organisation (e.g. posting, interviewing, pipeline) are out of scope for this version; the design must note this and explain how to extend them later | NOT APPLICABLE | STATED | p.2 (Sec 3) | Explicit scope exclusion and extension-plan rule. Merged former BR-48 into BR-21 (ID not reused). |
| BR-22 | Deviation documentation rule | Team departs from a mandatory Section 5 rule | Deviation, reason, and risk must be recorded in the schema justification document; undocumented deviation is scored as a defect | NOT APPLICABLE | STATED | p.4 (Sec 5) | Mandatory compliance rule. |
| BR-23 | Surrogate primary key (RG2) | Every entity table created | Entity must have a surrogate primary key whose type (e.g. 64-bit integer or UUID) is stated and applied consistently | NOT APPLICABLE | STATED | p.4 (Sec 5 RG2) | Keys and constraints rule. |
| BR-24 | Natural keys as unique constraints (RG2) | Natural key exists (e.g. national ID or source record ID) | Natural key is kept as a unique constraint, never as the primary key | NOT APPLICABLE | STATED | p.4 (Sec 5 RG2) | Keys and constraints rule. |
| BR-25 | Enforced foreign keys (RG2) | Foreign key relationship exists | Foreign key is enforced by a database constraint with stated update and delete behaviour | NOT APPLICABLE | STATED | p.4 (Sec 5 RG2) | Keys and constraints rule. |
| BR-26 | Database-level concurrency and licence enforcement (RG2) | Concurrency or licence limit applies | Limit must be enforced by the database through constraints or transactional locking, not only by the application, with the mechanism stated | NOT APPLICABLE | STATED | p.4 (Sec 5 RG2) | Keys and constraints rule. |
| BR-27 | Person name domain (RG3) | Person name column stored | Text, up to 150 characters, UTF-8, with no assumption about script or word order | NOT APPLICABLE | STATED | p.4 (Sec 5 RG3) | Standard domain rule. |
| BR-28 | Free text domain (RG3) | Free text column stored | Text, UTF-8, with a stated maximum length; unbounded text allowed only for content such as job descriptions and resume bodies with justification | NOT APPLICABLE | STATED | p.4 (Sec 5 RG3) | Standard domain rule. |
| BR-29 | Email address domain (RG3) | Email address column stored | Text, up to 254 characters, stored in lowercase, with a unique constraint where identifying a single account | NOT APPLICABLE | STATED | p.4 (Sec 5 RG3) | Standard domain rule. |
| BR-30 | Phone number domain (RG3) | Phone number column stored | Stored in E.164 format with country code, with a separate field for the country | NOT APPLICABLE | STATED | p.4 (Sec 5 RG3) | Standard domain rule. |
| BR-31 | Tax and registration identifier domain (RG3) | Tax or registration identifier stored | Stored as text with a country and type code, and stated validation rules | NOT APPLICABLE | STATED | p.4 (Sec 5 RG3) | Standard domain rule. |
| BR-32 | Money domain (RG3) | Money column stored | Fixed-precision decimal (never floating point) with a companion currency code column | NOT APPLICABLE | STATED | p.4 (Sec 5 RG3) | Standard domain rule. |
| BR-33 | Percentage and ratio domain (RG3) | Percentage or ratio column stored | Fixed-precision decimal with a stated range | NOT APPLICABLE | STATED | p.4 (Sec 5 RG3) | Standard domain rule. |
| BR-34 | Date domain (RG3) | Calendar date column stored | Stored as calendar date without time | NOT APPLICABLE | STATED | p.4 (Sec 5 RG3) | Standard domain rule. |
| BR-35 | Timestamp domain (RG3) | Timestamp column stored | Stored in UTC, with the time zone of the source recorded where it matters for display | NOT APPLICABLE | STATED | p.4 (Sec 5 RG3) | Standard domain rule. |
| BR-36 | Boolean flag domain (RG3) | Boolean flag column stored | Not null with a stated default value | NOT APPLICABLE | STATED | p.4 (Sec 5 RG3) | Standard domain rule. |
| BR-37 | Coordinates domain (RG3) | Geographic coordinates stored | Latitude and longitude with a stated precision and stated source | NOT APPLICABLE | STATED | p.4 (Sec 5 RG3) | Standard domain rule. |
| BR-38 | Standard audit columns (RG4) | Table holds business data | Must include created_at, created_by, updated_at, and updated_by columns | NOT APPLICABLE | STATED | p.4 (Sec 5 RG4) | Audit and lifecycle rule. |
| BR-39 | Soft-delete vs hard-delete classification (RG4) | Entity lifecycle defined | Each entity is classified as soft-deleted (carrying deleted_at and excluded from default queries) or hard-deleted, with the rule stated in the design | NOT APPLICABLE | STATED | p.4 (Sec 5 RG4) | Audit and lifecycle rule. |
| BR-40 | Per-column sensitive data tagging (RG6) | Column documented in data dictionary | Every column is tagged with exactly one class in the data dictionary: Public (may be shown without restriction), Internal (available to staff and to the owning organisation), Personal (identifies a person and requires access control and audit), or Sensitive (includes national identifiers, tax identifiers, bank or payment references, and credentials; requires encryption, tokenisation, or masking, with the approach stated in the security design note) | NOT APPLICABLE | STATED | p.4 (Sec 5 RG6) | Sensitive data classification rule. |
| BR-41 | User-entered content language storage (RG7) | User-entered content stored (e.g. job descriptions, resume text) | Stored once in the language it was entered, with the language recorded where it is known | NOT APPLICABLE | STATED | p.4 (Sec 5 RG7) | Multilingual data rule. |
| BR-42 | Reserved keyword check (RG1) | Table, column, or identifier named in schema | Reserved keywords for the chosen engine must not be used; participants must check reserved word lists for both MySQL and PostgreSQL where the design targets both | NOT APPLICABLE | STATED | p.4 (Sec 5 RG1, Compliance check) | Naming conventions rule. |
| BR-43 | Session release rule (RG2) | Active session counted against device limit | Design must state how an active session is counted against the device limit and how a session is released | NOT APPLICABLE | STATED | p.4 (Sec 5 RG2) | Device-limit enforcement rule. |
| BR-44 | Unknown vs not applicable storage (RG5) | Column can be missing, unknown, or not applicable | Where the difference matters, "unknown" and "not applicable" must be stored differently (e.g. undisclosed salary vs zero salary) | NOT APPLICABLE | STATED | p.4 (Sec 5 RG5) | Nullability and unknown values rule. |
| BR-45 | Sentinel-value prohibition (RG5) | Missing value represented in database | Sentinel values such as zero, "NA", or an empty string must not be used to mean "missing" | NOT APPLICABLE | STATED | p.4 (Sec 5 RG5) | Nullability and unknown values rule. |
| BR-46 | Single-owner module rule (Sec 7) | Every data domain item in Section 4 | Every item in Section 4 is owned by exactly one module | NOT APPLICABLE | STATED | p.6 (Sec 7 Modules) | Module ownership rule. |
| BR-47 | Tier 3 optional stretch module rule (Sec 7) | Team includes any Tier 3 domain | Tier 3 domains are optional and unassigned; teams taking them on must add them as a separate, clearly labelled module and record the decision in the schema justification document | NOT APPLICABLE | STATED | p.6 (Sec 7 Optional stretch coverage) | Optional coverage rule. |

### 3.5 Data entities (F5)

**Entities (F5.1, F5.2, F5.4, F5.5, F5.6)**

| ID | Entity | Key attributes | Stages | Data source | Sensitivity | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ENT-01 | User | id, email, phone, status, audit columns | NOT STATED | User entry | Personal | STATED | p.3 (Sec 4), p.6 (Sec 7) | Core identity entity (stages gap: GAP-38). |
| ENT-02 | Credential | id, user_id, credential_hash | NOT APPLICABLE | User entry | Sensitive | STATED | p.3 (Sec 4), p.6 (Sec 7), p.10 (B50, B56, B59), p.11 (B78) | Explicitly tagged Sensitive on p.10 B56; unique constraint on credentials specified on p.10 B59; password hashing referenced on p.11 B78. |
| ENT-03 | Role | id, code, name | NOT APPLICABLE | User entry | Internal | STATED | p.3 (Sec 4), p.6 (Sec 7) | Lookup/RBAC entity. |
| ENT-04 | Permission | id, code, resource, action | NOT APPLICABLE | User entry | Internal | STATED | p.6 (Sec 7), p.8 (B24, B27) | RBAC permission entity. |
| ENT-05 | Consent record | id, user_id, status, timestamps | NOT STATED | User entry | Personal | STATED | p.3 (Sec 4), p.6 (Sec 7), p.10 (B50) | Purpose and withdrawal details are NOT STATED (see GAP-24; stages gap: GAP-38). |
| ENT-06 | Audit event | id, actor_id, action, target, timestamp | NOT APPLICABLE | Calculated | Internal | STATED | p.3 (Sec 4), p.4 (Sec 5 RG4), p.6 (Sec 7) | Append-only. |
| ENT-07 | System error log | id, error details, timestamp | NOT APPLICABLE | Calculated | Internal | STATED | p.3 (Sec 4) | Operational error logging. |
| ENT-08 | Blocking entry | id, blocker_id, blocked_party_id, reason, timestamp | NOT APPLICABLE | User entry | Personal | CONFLICTING | p.2 (Sec 2, 3), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Mandatory rule on p.2 vs Tier 2 expected domain on p.3. |
| ENT-09 | Candidate profile | id, user_id, personal details, contact details, education, experience, skills, languages, completion score | NOT STATED | User entry | Personal | STATED | p.3 (Sec 4), p.6 (Sec 7) | Core candidate entity (stages gap: GAP-38). |
| ENT-10 | Resume version | id, candidate_id, template_id, body, language | NOT STATED | User entry | Personal | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Core workflow ("resume creation") on p.2 vs Tier 2 expected domain on p.3 (see GAP-39; stages gap: GAP-38). |
| ENT-11 | Assessment and score | id, candidate_id, assessment_id, score | NOT STATED | User entry | Personal | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2) | Core workflow on p.2 vs Tier 2 expected domain on p.3 (stages gap: GAP-38). |
| ENT-12 | Course enrolment | id, candidate_id, course_id, status | NOT STATED | User entry | Personal | STATED | p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Tier 2 expected domain (stages gap: GAP-38). |
| ENT-13 | Profile project | id, profile_id, role, duration, outcome | NOT APPLICABLE | User entry | Personal | STATED | p.3 (Sec 4), p.6 (Sec 7) | Covers candidate projects and gig projects. |
| ENT-14 | Employer/client organisation | id, name, locations, tax/registration identifiers, verification status, parent_id | NOT STATED | User entry | Sensitive | STATED | p.3 (Sec 4), p.6 (Sec 7) | Contains tax and registration identifiers (Sensitive per RG6; stages gap: GAP-38). |
| ENT-15 | Account profile | id, organisation_id, status, account_admin_id | NOT STATED | User entry | Internal | STATED | p.3 (Sec 4), p.6 (Sec 7) | Links accounts, hierarchy, and admins (stages gap: GAP-38). |
| ENT-16 | Job requirement | id, organisation_id, positions, requirements, publish_state, consultant_open | NOT STATED | User entry | Internal | STATED | p.3 (Sec 4), p.6 (Sec 7) | Includes salary min/max range (stages gap: GAP-38). |
| ENT-17 | Questionnaire | id, job_requirement_id, questions | NOT APPLICABLE | User entry | Internal | STATED | p.2 (Sec 2), p.6 (Sec 7) | Attached to job requirements. |
| ENT-18 | Job application | id, job_requirement_id, candidate_id, status | Applied, Shortlisted, Interviewed, Offered, Joined, Rejected | User entry | Personal | STATED | p.3 (Sec 4), p.6 (Sec 7) | Full hiring pipeline. |
| ENT-19 | Master data lookup | id, code, active_flag, sort_order | NOT APPLICABLE | NOT STATED | Public | STATED | p.3 (Sec 4), p.4 (Sec 5 RG3), p.6 (Sec 7) | Cities, states, countries, skills, qualifications, industries, roles, types, languages; data loading source not stated in source (see GAP-46). |
| ENT-20 | UI translation | id, ui_key, language_code, display_text | NOT APPLICABLE | NOT STATED | Public | STATED | p.4 (Sec 5 RG3, RG7), p.6 (Sec 7) | Keyed translation rows; data loading source not stated in source (see GAP-46). |
| ENT-21 | Gig request | id, requester_id, start_at, end_at, pricing_type, price, currency_code | NOT STATED | User entry | Internal | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Short-duration project request (stages gap: GAP-38). |
| ENT-22 | Gig worker profile | id, user_id, availability, service_offerings, charge_rate, currency_code | NOT APPLICABLE | User entry | Personal | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Separate from permanent/temp candidate profile. |
| ENT-23 | Gig application | id, gig_request_id, gig_worker_id, status | Applied, Accepted, Rejected | User entry | Personal | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | One-way bidding application. |
| ENT-24 | Gig assignment and handoff | id, gig_application_id, handoff_ref, start_at, end_at, reconciled_status | NOT STATED | External system | Internal | STATED | p.2 (Sec 2), p.3 (Sec 4), p.5 (Sec 6) | Mixed origin: handoff_ref and assignment window (start_at, end_at) are created internally by the platform, while reconciled_status is received from the external gig fulfilment system (p.2 Sec 2, p.5 Sec 6; stages gap: GAP-38). |
| ENT-25 | Gig worker list/blacklist entry | id, requester_id, gig_worker_id, list_type | NOT APPLICABLE | User entry | Internal | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Favourite and blacklist entries. |
| ENT-26 | Gig rating | id, gig_assignment_id, requester_id, rating_value | NOT APPLICABLE | User entry | Internal | STATED | p.2 (Sec 2), p.3 (Sec 4), p.6 (Sec 7) | Rating for completed gigs. |
| ENT-27 | Gig earnings reference | id, gig_assignment_id, estimated, total, projected, currency_code | NOT APPLICABLE | External system | Sensitive | STATED | p.2 (Sec 2), p.3 (Sec 4), p.5 (Sec 6) | Sourced from external fulfilment system. |
| ENT-28 | Licence and seat allocation | id, account_id, max_users, max_devices_per_user, user_id | NOT STATED | User entry | Internal | STATED | p.3 (Sec 4), p.4 (Sec 5 RG9), p.6 (Sec 7) | Positive-integer limits enforced (stages gap: GAP-38). |
| ENT-29 | Registered device | id, user_id, device_identifier, status | NOT STATED | User entry | Internal | STATED | p.3 (Sec 4), p.4 (Sec 5 RG9), p.6 (Sec 7) | Used for device-limit enforcement (stages gap: GAP-38). |
| ENT-30 | Session | id, user_id, device_id, started_at, last_activity_at, ended_at, status | Active, Expired, Revoked | Calculated | Personal | STATED | p.3 (Sec 4), p.4 (Sec 5 RG9), p.6 (Sec 7) | Expired/revoked excluded from limit count. |
| ENT-31 | Sourcing request | id, job_requirement_id, consultant_id, decision | Requested, Accepted, Declined | User entry | Internal | STATED | p.3 (Sec 4), p.6 (Sec 7), p.9 (B37) | Consultant sourcing workflow. |
| ENT-32 | Outreach batch and recipient | id, actor_id, candidate_id, batch_id, timestamp | NOT STATED | User entry | Personal | STATED | p.2 (Sec 2), p.6 (Sec 7), p.9 (B37) | Bulk outreach tracking (stages gap: GAP-38). |
| ENT-33 | Candidate shortlist | id, job_requirement_id, candidate_id, actor_id | NOT APPLICABLE | User entry | Internal | STATED | p.3 (Sec 4), p.6 (Sec 7) | Referenced by Sourcing module. |
| ENT-34 | Subscription plan and period | id, licence_id, plan_id, start_at, end_at, renewal_status, entitlements | Active, Renewed, Cancelled | User entry | Internal | STATED | p.3 (Sec 4), p.4 (Sec 5 RG10), p.6 (Sec 7) | Non-overlapping per licence. |
| ENT-35 | Wallet and ledger entry | id, wallet_id, entry_type, amount, currency_code, reference_entry_id | NOT APPLICABLE | Calculated | Sensitive | STATED | p.3 (Sec 4), p.4 (Sec 5 RG10), p.6 (Sec 7) | Append-only ledger. |
| ENT-36 | Payment order, invoice, and refund | id, subscription_id, gateway_ref, status, amount, currency_code | NOT STATED | User entry | Sensitive | STATED | p.3 (Sec 4), p.4 (Sec 5 RG10), p.5 (Sec 6) | Mixed origin: payment order, invoice, and refund records are initiated internally by user/platform actions, while gateway_ref and payment status are received from the external payment gateway; no raw card/bank data stored (p.3 Sec 4, p.5 Sec 6; stages gap: GAP-38). |
| ENT-37 | Profile download history | id, actor_id, candidate_id, downloaded_at, credit_deduction | NOT APPLICABLE | Calculated | Personal | STATED | p.3 (Sec 4), p.4 (Sec 5 RG10), p.6 (Sec 7) | Append-only history. |
| ENT-38 | Profile view history | id, actor_id, candidate_id, viewed_at | NOT APPLICABLE | Calculated | Personal | STATED | p.3 (Sec 4 Tier 2), p.4 (Sec 5 RG10), p.6 (Sec 7) | Append-only history. |
| ENT-39 | Notification and preference | id, user_id, channel, preference_type, delivery_status, language_code | NOT STATED | User entry | Personal | STATED | p.3 (Sec 4), p.5 (Sec 6), p.6 (Sec 7) | Covers alert, notification, language, and privacy preferences (stages gap: GAP-38). |
| ENT-40 | Community post and reaction | id, user_id, content, reaction_type | NOT APPLICABLE | User entry | Personal | STATED | p.3 (Sec 4 Tier 2), p.4 (Sec 5 RG6), p.6 (Sec 7) | Tier 2 expected domain; tagged Personal because records link to user_id and require access control and audit per p.4 (Sec 5 RG6). |
| ENT-41 | Support ticket and FAQ | id, user_id, subject, status, faq_answer | NOT STATED | User entry | Internal | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Core workflow on p.2 vs Tier 2 expected domain on p.3 (stages gap: GAP-38). |
| ENT-42 | Referral event | id, referrer_id, referred_id, timestamp | NOT APPLICABLE | User entry | Personal | STATED | p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Tier 2 expected domain. |
| ENT-43 | Analytics mart object | id, dimension_keys, metric_values, refresh_at | NOT APPLICABLE | Calculated | Internal | STATED | p.6 (Sec 7), p.10 (B49, B52) | Star schema dimensions, facts, and KPI aggregates. |
| ENT-44 | Candidate job search history | id, candidate_id, search_query_params, searched_at | NOT APPLICABLE | Calculated | Personal | CONFLICTING | p.2 (Sec 2), p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Core workflow on p.2 vs Tier 2 expected domain on p.3 (see GAP-42). |
| ENT-45 | Candidate activity log | id, candidate_id, activity_type, occurred_at | NOT APPLICABLE | Calculated | Personal | STATED | p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Tracks login, profile update, and resume download events (Tier 2 expected domain). |
| ENT-46 | Bookmark history | id, actor_id, candidate_id, job_requirement_id, bookmarked_at | NOT APPLICABLE | User entry | Internal | STATED | p.3 (Sec 4 Tier 2), p.6 (Sec 7) | Shortlist and bookmark history for employers and recruiters (Tier 2 expected domain). |
| ENT-47 | Login attempt and history | id, user_id, device_id, attempted_at, outcome | NOT APPLICABLE | Calculated | Personal | STATED | p.3 (Sec 4 Tier 1), p.6 (Sec 7), p.9 (B36) | Tracks login history and login attempts for device/session auditing. |
| ENT-48 | Outbound social share event | id, user_id, target_ref, channel, shared_at | NOT APPLICABLE | User entry | Personal | STATED | p.5 (Sec 6) | Outbound links and share events only; no external post content stored. |
| ENT-49 | Revocation event | id, user_id, device_id, session_id, revoked_by, reason, revoked_at | NOT APPLICABLE | Calculated | Internal | STATED | p.4 (Sec 5 RG9), p.9 (B36) | Auditable event recorded when a device or session is revoked (p.9 B36 explicitly lists revocation events). |
| ENT-50 | Identity verification outcome and token | id, user_id, verification_outcome, verification_token, verified_at | NOT APPLICABLE | External system | Sensitive | STATED | p.5 (Sec 6) | Stores verification outcome and token from external identity verification service; no raw national identity numbers stored in clear text. |

**Relationships (F5.3)**

| From | Relationship | To | Source |
| --- | --- | --- | --- |
| ENT-01 | One to many | ENT-02 | p.10 (B53) |
| ENT-01 | Many to many | ENT-03 | p.8 (B27) |
| ENT-03 | Many to many | ENT-04 | p.8 (B27) |
| ENT-01 | One to many | ENT-05 | p.10 (B53) |
| ENT-01 | One to many | ENT-06 | p.10 (B53) |
| ENT-01 | One to many | ENT-07 | p.3 (Sec 4), p.6 (Sec 7) (INFERRED — optional actor reference for logged system errors) |
| ENT-01 | One to many | ENT-08 | p.10 (B53) |
| ENT-01 | One to one | ENT-09 | p.3 (Sec 4), p.6 (Sec 7) (INFERRED) |
| ENT-09 | One to many | ENT-10 | p.3 (Sec 4 Tier 2) |
| ENT-09 | One to many | ENT-11 | p.2 (Sec 2), p.3 (Sec 4 Tier 2) |
| ENT-09 | One to many | ENT-12 | p.3 (Sec 4 Tier 2) |
| ENT-09 | One to many | ENT-13 | p.3 (Sec 4) |
| ENT-14 | One to many | ENT-15 | p.3 (Sec 4), p.8 (B28) |
| ENT-15 | One to many | ENT-35 | p.3 (Sec 4), p.6 (Sec 7), p.9 (B41) (INFERRED — account holds wallet/ledger entries) |
| ENT-14 | One to many | ENT-16 | p.3 (Sec 4), p.6 (Sec 7) |
| ENT-16 | One to many | ENT-17 | p.2 (Sec 2) |
| ENT-16 | One to many | ENT-18 | p.3 (Sec 4) |
| ENT-09 | One to many | ENT-18 | p.3 (Sec 4) |
| ENT-19 | One to many | ENT-20 | p.4 (Sec 5 RG3, RG7) (INFERRED) |
| ENT-21 | One to many | ENT-23 | p.2 (Sec 2), p.8 (B26) |
| ENT-22 | One to many | ENT-23 | p.2 (Sec 2), p.8 (B26) |
| ENT-23 | One to one | ENT-24 | p.2 (Sec 2), p.8 (B29) |
| ENT-24 | One to one | ENT-26 | p.2 (Sec 2), p.8 (B29) |
| ENT-24 | One to many | ENT-27 | p.2 (Sec 2), p.5 (Sec 6) |
| ENT-14 | One to many | ENT-25 | p.2 (Sec 2) |
| ENT-28 | One to many | ENT-01 | p.9 (B39) |
| ENT-01 | One to many | ENT-29 | p.9 (B39) |
| ENT-29 | One to many | ENT-30 | p.9 (B39) |
| ENT-16 | One to many | ENT-31 | p.9 (B40) |
| ENT-01 | One to many | ENT-31 | p.9 (B40) |
| ENT-09 | One to many | ENT-32 | p.9 (B40) |
| ENT-16 | One to many | ENT-33 | p.6 (Sec 7), p.9 (B40) |
| ENT-28 | One to many | ENT-34 | p.9 (B41) |
| ENT-34 | One to many | ENT-36 | p.9 (B41) |
| ENT-36 | One to many | ENT-35 | p.4 (Sec 5 RG10), p.9 (B41) (INFERRED — payment orders/refunds post ledger entries) |
| ENT-09 | One to many | ENT-37 | p.3 (Sec 4) |
| ENT-09 | One to many | ENT-38 | p.3 (Sec 4 Tier 2) |
| ENT-01 | One to many | ENT-39 | p.10 (B51) |
| ENT-01 | One to many | ENT-40 | p.10 (B51) |
| ENT-01 | One to many | ENT-41 | p.2 (Sec 2), p.10 (B48) |
| ENT-01 | One to many | ENT-42 | p.10 (B48) |
| ENT-18 | One to many | ENT-43 | p.10 (B49, B52) (INFERRED) |
| ENT-09 | One to many | ENT-44 | p.3 (Sec 4 Tier 2) |
| ENT-09 | One to many | ENT-45 | p.3 (Sec 4 Tier 2) |
| ENT-01 | One to many | ENT-46 | p.3 (Sec 4 Tier 2), p.6 (Sec 7) (INFERRED — employer/recruiter actor creates bookmarks) |
| ENT-01 | One to many | ENT-47 | p.3 (Sec 4 Tier 1), p.9 (B36) |
| ENT-01 | One to many | ENT-48 | p.5 (Sec 6) (INFERRED — user initiates outbound share event) |
| ENT-01 | One to many | ENT-49 | p.4 (Sec 5 RG9), p.9 (B36) |
| ENT-29 | One to many | ENT-49 | p.4 (Sec 5 RG9), p.9 (B36) (INFERRED — optional link to revoked device) |
| ENT-30 | One to many | ENT-49 | p.4 (Sec 5 RG9), p.9 (B36) (INFERRED — optional link to revoked session) |
| ENT-01 | One to many | ENT-50 | p.5 (Sec 6) |

## 4. Non-functional requirements

### 4.1 Scalability (N1)

| ID | Sub-parameter | Target and unit | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SCA-01 | N1.1 Total users | NOT STATED | Whole system | NOT STATED | NOT STATED | Source gives candidate profile counts only (see NFR-SCA-03), not total users across employers, recruiters, consultants, admins, TPOs, and guests (see GAP-41). |
| NFR-SCA-02 | N1.2 Peak users | NOT STATED | Whole system | NOT STATED | NOT STATED | Concurrent active user target not specified. |
| NFR-SCA-03 | N1.3 Data volume | Full scale: 10 million candidate profiles, 1 million job requirements, 100 million applications; Laptop scale: 1 million candidate profiles, 100,000 job requirements, 5 million applications | Whole system | STATED | p.5 (Sec 6) | Extrapolation model required from laptop scale to full scale (documented in Sec 7). |
| NFR-SCA-04 | N1.4 Growth | NOT STATED | Whole system | NOT STATED | NOT STATED | Annual growth percentage not stated. |
| NFR-SCA-05 | N1.5 Response time | NOT STATED | Whole system | NOT STATED | NOT STATED | p50/p95/p99 measured in B70, but no SLA target given. |
| NFR-SCA-06 | N1.6 Availability | NOT STATED | Whole system | NOT STATED | NOT STATED | Monthly uptime percentage not stated. |

### 4.2 Compliance (N2)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-CMP-01 | N2.1 Law or standard | NOT STATED | Whole system | NOT STATED | NOT STATED | No specific statute or standard named in source. |
| NFR-CMP-02 | N2.2 Obligation | NOT STATED | Whole system | NOT STATED | NOT STATED | Dependent on missing N2.1 law/standard. |
| NFR-CMP-03 | N2.3 Consent | Consent records must be modelled; purpose and withdrawal method are NOT STATED | Whole system | STATED | p.3 (Sec 4), p.6 (Sec 7) | Gap logged for missing consent purpose and withdrawal details (GAP-24). |
| NFR-CMP-04 | N2.4 Data retention | Retention rules for candidate data (deletion on request and on inactivity) must be stated per entity and implemented in schema or scheduled process; exact months/years NOT STATED | Whole system | STATED | p.4 (Sec 5 RG4) | Gap logged for missing numeric retention period (GAP-25). |
| NFR-CMP-05 | N2.5 Data location | NOT STATED | Whole system | NOT STATED | NOT STATED | Data residency country/region not stated. |
| NFR-CMP-06 | N2.6 Audit evidence | Completed Section 5 rule compliance table (with documented deviations and reasons), backup/restore log, and consolidated security design note | Whole system | STATED | p.4 (Sec 5), p.11 (B80, B81) | Compliance deliverables; runtime audit log is covered in NFR-SEC-04 and module access-rule tests in NFR-SEC-05. |

### 4.3 Security (N3)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-SEC-01 | N3.1 Sign-in | Password | Whole system | STATED | p.11 (B78) | Password hashing referenced in threat model; OTP/SSO/MFA not stated. |
| NFR-SEC-02 | N3.2 Access control | By role | Whole system | STATED | p.2 (Sec 3), p.11 (B78) | Enforced in DB/access layer with company, consultant, and blocking scoping. |
| NFR-SEC-03 | N3.3 Encryption | Encryption, tokenisation, or masking is required for Sensitive data columns (national identifiers, tax identifiers, bank or payment references, and credentials) and also for contact details (B75) and candidate contact details in notifications and community (B77); whether encryption applies in transit, at rest, or both is NOT STATED | Whole system | STATED | p.4 (Sec 5 RG6), p.11 (B75–B77) | Protection approach must be stated in the security design note; transit vs rest scope is not specified (see GAP-27). |
| NFR-SEC-04 | N3.4 Audit log | Every sensitive action, attempts to exceed licence device limit, and revoking a device or session | Whole system | STATED | p.2 (Sec 3), p.4 (Sec 5 RG4, RG9) | Append-only audit records. |
| NFR-SEC-05 | N3.5 Threat protection | Threat model and controls covering access control by role, audit trail, password hashing, and session controls; access-rule tests per module | Whole system | STATED | p.11 (B78, B79) | Specific attack classes beyond access/session/credential controls are not stated. |
| NFR-SEC-06 | N3.6 Backup and recovery | NOT STATED | Whole system | NOT STATED | p.11 (B80) | B80 references "RTO in Section 10", which does not exist in the PDF; RPO is not stated. |

### 4.4 User experience (N4)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-UX-01 | N4.1 Devices | NOT STATED | Whole system | NOT STATED | NOT STATED | Supported device classes (Web/Mobile/Tablet) not stated. |
| NFR-UX-02 | N4.2 Accessibility | NOT STATED | Whole system | NOT STATED | NOT STATED | WCAG level not stated. |
| NFR-UX-03 | N4.3 Languages | Multilingual UI data support in UTF-8 end to end with keyed translation table and default-language fallback; specific supported languages NOT STATED | Whole system | STATED | p.2 (Sec 1), p.4 (Sec 5 RG7) | Gap logged for missing list of supported languages (GAP-31). |
| NFR-UX-04 | N4.4 Ease of use | NOT STATED | Whole system | NOT STATED | NOT STATED | No time or click target stated. |
| NFR-UX-05 | N4.5 Notifications | Notifications and job alerts delivered via email, SMS, and messaging app | MOD-10 | STATED | p.2 (Sec 2), p.5 (Sec 6) | External provider boundary. |
| NFR-UX-06 | N4.6 Error help | NOT STATED | Whole system | NOT STATED | NOT STATED | User-facing error guidance not stated (UI is out of scope). |

### 4.5 Multi-tenancy (N5)

| ID | Sub-parameter | Requirement | Applies to | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-MT-01 | N5.1 Tenancy needed | Yes | Whole system | INFERRED | p.2 (Sec 3), p.3 (Sec 4), p.4 (Sec 5 RG9) | Multiple employer/client organisations, account hierarchy, company-scoped recruiter access, and per-licence limits imply multi-tenancy; term not explicitly used. |
| NFR-MT-02 | N5.2 Tenant | Employer/client organisation or account | Whole system | INFERRED | p.3 (Sec 4), p.6 (Sec 7) | Source models accounts, account admins, and organisation hierarchy without explicitly naming the tenant boundary. |
| NFR-MT-03 | N5.3 Data separation | NOT STATED | Whole system | NOT STATED | NOT STATED | Shared tables vs separate schemas vs separate databases not specified. |
| NFR-MT-04 | N5.4 Tenant settings | NOT STATED | Whole system | NOT STATED | NOT STATED | Tenant-configurable settings not specified. |
| NFR-MT-05 | N5.5 Tenant administrator | Account Admin | Whole system | INFERRED | p.2 (Sec 3), p.3 (Sec 4), p.6 (Sec 7) | Account Admin role and account administrators exist, but exact administrative capabilities are not detailed. |
| NFR-MT-06 | N5.6 Tenant limits | Maximum number of users per licence and maximum number of devices per user (positive integers) | MOD-07 | STATED | p.3 (Sec 4), p.4 (Sec 5 RG9) | Numeric limit values per plan are not stated (see GAP-47). |

## 5. Links

| Feature | Business requirement it meets | Business rules that control it | Entities it uses |
| --- | --- | --- | --- |
| FEA-01 | BRQ-01 | NONE | ENT-19 |
| FEA-02 | BRQ-01 | NONE | ENT-20 |
| FEA-03 | BRQ-01, BRQ-03, BRQ-06 | BR-07, BR-11, BR-27, BR-29, BR-30 | ENT-09, ENT-13 |
| FEA-04 | BRQ-03 | BR-41 | ENT-10 |
| FEA-05 | BRQ-03 | NONE | ENT-11 |
| FEA-06 | BRQ-03 | BR-18 | ENT-09, ENT-12, ENT-33, ENT-38, ENT-42, ENT-45, ENT-46 |
| FEA-07 | BRQ-01, BRQ-02 | BR-08, BR-09, BR-19, BR-20, BR-28, BR-32, BR-41 | ENT-16, ENT-17 |
| FEA-08 | BRQ-02, BRQ-05 | BR-10 | ENT-16, ENT-18, ENT-44 |
| FEA-09 | BRQ-02, BRQ-05 | BR-08, BR-10 | ENT-18 |
| FEA-10 | BRQ-01 | BR-07, BR-11, BR-12, BR-21 | ENT-01, ENT-02, ENT-03, ENT-04, ENT-05, ENT-50 |
| FEA-11 | BRQ-01 | BR-12, BR-38 | ENT-06, ENT-07 |
| FEA-12 | BRQ-03 | BR-10 | ENT-08 |
| FEA-13 | BRQ-01, BRQ-06 | BR-08, BR-21, BR-31, BR-37 | ENT-14, ENT-15 |
| FEA-14 | BRQ-04 | BR-01, BR-19, BR-32 | ENT-21 |
| FEA-15 | BRQ-04 | BR-03 | ENT-22, ENT-13 |
| FEA-16 | BRQ-04 | BR-02, BR-06 | ENT-23, ENT-24 |
| FEA-17 | BRQ-04 | NONE | ENT-25 |
| FEA-18 | BRQ-04 | BR-04, BR-05 | ENT-24, ENT-26, ENT-27 |
| FEA-19 | BRQ-01 | BR-13, BR-26 | ENT-28 |
| FEA-20 | BRQ-01 | BR-12, BR-14, BR-15, BR-26, BR-43 | ENT-29, ENT-30, ENT-47, ENT-49 |
| FEA-21 | BRQ-02 | BR-09 | ENT-31 |
| FEA-22 | BRQ-02 | BR-08, BR-09, BR-10 | ENT-32, ENT-33 |
| FEA-23 | BRQ-01, BRQ-04 | BR-17, BR-19 | ENT-34 |
| FEA-24 | BRQ-01, BRQ-04 | BR-16, BR-32 | ENT-35, ENT-36 |
| FEA-25 | BRQ-01, BRQ-04 | BR-18 | ENT-37 |
| FEA-26 | BRQ-03 | NONE | ENT-39 |
| FEA-27 | BRQ-03 | NONE | ENT-40, ENT-48 |
| FEA-28 | BRQ-03 | NONE | ENT-41 |
| FEA-29 | BRQ-02, BRQ-05 | NONE | ENT-43 |

| Obligation | Entities covered |
| --- | --- |
| NFR-CMP-02 (NOT STATED) | NOT APPLICABLE |

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| GAP-01 | NOT STATED — Source document version and date | Sec 1 (Document details) | What is the official version number and publication date of the docket? | NOT STATED | NOT STATED |
| GAP-02 | CONFLICTING — Master data module inclusion in Phase 1 | MOD-01 (p.6 vs p.7 B3) | Is Master data designed as a Common Phase 1 module by the team (p.6) or excluded from Phase 1 B3 (p.7)? | NOT STATED | NOT STATED |
| GAP-03 | CONFLICTING — Administration shared items ownership and phase | MOD-04 (p.6 vs p.10 B50) | Are credentials, consent records, identity sessions, audit trail, and blocking lists owned by Member A in Phase 2 or Team in Phase 4? | NOT STATED | NOT STATED |
| GAP-04 | CONFLICTING — Gig marketplace phase | MOD-06 (p.6 vs p.8) | Is Gig marketplace part of Phase 3 (p.6) or Phase 2 (p.8)? | NOT STATED | NOT STATED |
| GAP-05 | CONFLICTING — Notifications, preferences and community phase and owner | MOD-10 (p.6 vs p.10) | Is Notifications, preferences and community in Phase 3 owned by an Assigned member (p.6) or Phase 4 owned by Team (p.10)? | NOT STATED | NOT STATED |
| GAP-06 | CONFLICTING — Analytics layer phase and owner | MOD-11 (p.6 vs p.10) | Is Analytics layer and reporting marts in Phase 3 owned by an Assigned member (p.6) or Phase 4 owned by Team (p.10)? | NOT STATED | NOT STATED |
| GAP-07 | CONFLICTING — Module count prose ("six individual modules") vs table (eight individual modules) | p.6 (Sec 7 Modules) | Are there 6 individual modules or 8 individual modules (2 in Phase 2 + 6 in Phase 3)? | NOT STATED | NOT STATED |
| GAP-08 | CONFLICTING — Team size (3 to 5 on p.1 vs Member A/B/C only on p.7–11) | p.1, p.6, p.7–11 | How should modules be allocated if team size is 4 or 5? | NOT STATED | NOT STATED |
| GAP-09 | CONFLICTING — Self-assessments priority (core workflow vs Tier 2 expected) | FEA-05, FR-05, ENT-11 (p.2 vs p.3) | Are candidate self-assessments mandatory (Tier 1/core) or optional with justification (Tier 2)? | NOT STATED | NOT STATED |
| GAP-10 | CONFLICTING — Blocking lists priority (core workflow/rule vs Tier 2 expected) | FEA-12, FR-12, WF-07, ENT-08 (p.2 vs p.3) | Are blocking lists mandatory (Tier 1/core rule) or Tier 2 expected? | NOT STATED | NOT STATED |
| GAP-11 | CONFLICTING — Support tickets and FAQs priority (core workflow vs Tier 2 expected) | FEA-28, FR-28, WF-10, ENT-41 (p.2 vs p.3) | Are support tickets and FAQs mandatory (Tier 1/core) or Tier 2 expected? | NOT STATED | NOT STATED |
| GAP-12 | NOT STATED — Missing referenced Section 12 | p.2 (Scope) | Where is Section 12 referenced for laptop-scale loading rules? | NOT STATED | NOT STATED |
| GAP-13 | NOT STATED — Missing module design checklist in Section 7 | p.4 (Compliance check) | Where is the module design checklist referenced as being in Section 7? | NOT STATED | NOT STATED |
| GAP-14 | NOT STATED — Missing referenced Section 8 (KPIs) | p.6 (Sec 7), p.10 (B49) | Which KPIs must the analytics layer and reporting marts support? | NOT STATED | NOT STATED |
| GAP-15 | NOT STATED — Missing referenced Section 10 (latency method and RTO) | p.11 (B70, B80) | What are the baseline latency measurement method and target RTO value? | NOT STATED | NOT STATED |
| GAP-16 | NOT STATED — Exact permissions for Super Admin, Admin, Account Admin, Guest, and TPO | ACT-01..04, ACT-09, Permissions | What exact View/Create/Edit/Approve/Delete permissions apply to each role across every feature? | NOT STATED | NOT STATED |
| GAP-17 | NOT STATED — Success measures for BRQ-01 to BRQ-04 | BRQ-01, BRQ-02, BRQ-03, BRQ-04 | What numeric targets define success for legacy consolidation, pipeline view, retention, and gig revenue? | NOT STATED | NOT STATED |
| GAP-18 | NOT STATED — External boundary failure, idempotency, ownership, and audit rules | ACT-10 to ACT-18 (p.5 Sec 6) | Which party owns each external boundary and what are the required failure, idempotency, and audit rules? | NOT STATED | NOT STATED |
| GAP-19 | NOT STATED — Peak concurrent users | NFR-SCA-02 | How many users must be active simultaneously at peak load? | NOT STATED | NOT STATED |
| GAP-20 | NOT STATED — Annual growth rate | NFR-SCA-04 | What percentage annual growth is expected in users, jobs, and applications? | NOT STATED | NOT STATED |
| GAP-21 | NOT STATED — Response time SLA | NFR-SCA-05 | What is the maximum acceptable latency (seconds) at peak load? | NOT STATED | NOT STATED |
| GAP-22 | NOT STATED — Availability SLA | NFR-SCA-06 | What monthly uptime percentage must Talentra achieve? | NOT STATED | NOT STATED |
| GAP-23 | NOT STATED — Applicable laws and standards | NFR-CMP-01, NFR-CMP-02 | Which privacy, employment, or financial laws/standards apply (e.g. DPDP, GDPR, PCI)? | NOT STATED | NOT STATED |
| GAP-24 | NOT STATED — Consent purpose and withdrawal mechanism | NFR-CMP-03, ENT-05 | What consent purposes are tracked and how may users withdraw consent? | NOT STATED | NOT STATED |
| GAP-25 | NOT STATED — Numeric data retention duration | NFR-CMP-04 | How many months or years must candidate and operational records be kept before archival or deletion? | NOT STATED | NOT STATED |
| GAP-26 | NOT STATED — Data residency location | NFR-CMP-05 | In which country or region must Talentra data reside? | NOT STATED | NOT STATED |
| GAP-27 | NOT STATED — Encryption scope (In transit, At rest, Both) and exact tokenisation vs masking assignment per Sensitive field | NFR-SEC-03 | Must encryption apply in transit, at rest, or both, and which Sensitive fields use tokenisation vs masking? | NOT STATED | NOT STATED |
| GAP-28 | NOT STATED — RPO and RTO values | NFR-SEC-06 | What are the maximum acceptable data loss (RPO) and downtime (RTO) in hours? | NOT STATED | NOT STATED |
| GAP-29 | NOT STATED — Supported devices | NFR-UX-01 | Which client devices (Web, Mobile, Tablet) must the platform support? | NOT STATED | NOT STATED |
| GAP-30 | NOT STATED — Accessibility standard | NFR-UX-02 | Which WCAG level (A, AA, AAA) applies? | NOT STATED | NOT STATED |
| GAP-31 | NOT STATED — List of supported UI languages | NFR-UX-03 | Which languages and scripts must the translation table support initially? | NOT STATED | NOT STATED |
| GAP-32 | NOT STATED — Ease of use target | NFR-UX-04 | Are there target seconds or click counts for main user tasks? | NOT STATED | NOT STATED |
| GAP-33 | NOT STATED — Error help guidance | NFR-UX-06 | What guidance should users see when operations fail? | NOT STATED | NOT STATED |
| GAP-34 | NOT STATED — Multi-tenant data separation and tenant settings | NFR-MT-03, NFR-MT-04 | Should tenants use shared tables, separate schemas, or separate databases, and what settings can each tenant change? | NOT STATED | NOT STATED |
| GAP-35 | Missing link — Business rules controlling FEA-01, 02, 05, 17, 26, 27, 28, 29 | Section 5 (Links table) | Do any business rules govern master data, translations, self-assessments, gig lists, notifications, community, support, or analytics marts? | NOT STATED | NOT STATED |
| GAP-36 | NOT STATED — 13 non-outage workflow step exceptions | WF-01.3, 02.1, 02.2, 03.1, 03.3, 04.1, 05.2, 06.2, 07.1, 08.2, 10.1, 11.3, 11.5 | What exception or failure handling applies to each of these 13 workflow steps? | NOT STATED | NOT STATED |
| GAP-37 | NOT STATED — Goals for actors ACT-01, ACT-02, ACT-03, ACT-04, and ACT-09 | ACT-01, ACT-02, ACT-03, ACT-04, ACT-09 | What are the specific business goals and duties of Super Admin, Admin, Account Admin, Guest, and Placement Officer (TPO)? | NOT STATED | NOT STATED |
| GAP-38 | NOT STATED — Lifecycle stages for 17 entities | ENT-01, 05, 09–12, 14–16, 21, 24, 28, 29, 32, 36, 39, 41 | What explicit lifecycle status values and transitions apply to these 17 entities? | NOT STATED | NOT STATED |
| GAP-39 | CONFLICTING — Resume creation priority (core workflow vs Tier 2 expected) | FEA-04, FR-04, WF-01, ENT-10 (p.2 vs p.3) | Are resume versions and templates mandatory (Tier 1/core workflow) or optional with justification (Tier 2)? | NOT STATED | NOT STATED |
| GAP-40 | NOT STATED — Analytics object naming prefix string | FR-29, MOD-11 (p.4 Sec 5 RG8) | What exact naming prefix must distinguish analytical objects from transactional tables? | NOT STATED | NOT STATED |
| GAP-41 | NOT STATED — Total user count across all actor types | NFR-SCA-01 (p.2 Sec 1, p.5 Sec 6) | What is the total user count including employers, recruiters, consultants, admins, TPOs, and guests (not only candidate profiles)? | NOT STATED | NOT STATED |
| GAP-42 | CONFLICTING — Job search and application history priority (core workflow vs Tier 2 expected) | FEA-08, FR-08, ENT-44 (p.2 vs p.3) | Are job search and application history records mandatory (core workflow) or optional with justification (Tier 2)? | NOT STATED | NOT STATED |
| GAP-43 | CONFLICTING — Referral ownership split between MOD-02 and MOD-10 | MOD-02, MOD-10, FEA-06, FR-06 (p.6 Sec 7) | Does referral tracking/events belong to Profile (MOD-02) or Notifications, preferences and community (MOD-10)? | NOT STATED | NOT STATED |
| GAP-44 | CONFLICTING — Phase 5 Member A/B/C module reassignment | MOD-04 to MOD-11 (p.8–10 vs p.11 B62–B64, B67–B69, B71–B73, B75–B77) | Why does Phase 5 assign Member A to Admin/Org/Gig, Member B to Licences/Sourcing/Subscriptions, and Member C to Notifications/Analytics/Shared items instead of the individual module owners from Phases 2–4? | NOT STATED | NOT STATED |
| GAP-45 | INFERRED — ACT-20 Roles held (ROL-10 Gig worker inferred) | ACT-20, ROL-10 (p.2 Sec 2, p.3 Sec 4) | Should Gig worker have a formal separate RBAC role distinct from Candidate (ROL-05)? | NOT STATED | NOT STATED |
| GAP-46 | NOT STATED — Data loading source for Master data lookup and UI translation | ENT-19, ENT-20 (p.3 Sec 4, p.4 RG3/RG7, p.6 Sec 7) | How are master reference lookups and UI translations initially populated and maintained (manual entry, seed script, or external source)? | NOT STATED | NOT STATED |
| GAP-47 | NOT STATED — Numeric licence user and device limits per plan | NFR-MT-06 (p.3 Sec 4, p.4 Sec 5 RG9) | What numeric maximum users per licence and maximum devices per user apply to each subscription plan? | NOT STATED | NOT STATED |
| GAP-48 | CONFLICTING — p.6 prose "Two further items" vs 5 Tier 3 optional stretch items | p.6 (Sec 7 Modules vs Optional stretch coverage) | Are there two optional stretch items or five (salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, feature flags)? | NOT STATED | NOT STATED |
| GAP-49 | NOT STATED — Gig worker omitted from Section 1 stakeholders and Section 3 actors | STK-08, ACT-20 (p.2 Sec 1–3) | Should Gig worker be formally listed as a stakeholder in Section 1 and an actor in Section 3 alongside Candidate? | NOT STATED | NOT STATED |
| GAP-50 | NOT STATED — Maximum message body length required for notification audit | FR-26 (p.5 Sec 6) | What maximum notification message body length (characters/bytes) may be stored for audit purposes? | NOT STATED | NOT STATED |
| GAP-51 | CONFLICTING — Consultant openness dual ownership between MOD-03 and MOD-08 | MOD-03, MOD-08 (p.3 Sec 4 Tier 1 vs p.6 Sec 7) | Does consultant openness belong to Jobs and Applications (MOD-03, p.3 Tier 1) or Sourcing and consultant requests (MOD-08, p.6 Sec 7), given the single-owner rule (BR-46)? | NOT STATED | NOT STATED |

## 7. Text left out

| Source | What it covers | Why it was left out |
| --- | --- | --- |
| p.1 (Cover) | Hackathon duration (2 days), confidentiality notice, engine choice (PostgreSQL or MySQL) | Project administration / technology preference, not a product requirement. |
| p.2 (Sec 1 Scope) | Hackathon deliverable list (seed data, panel defence, UI out of scope, integrating with live external services out of scope, ETL out of scope) | Project/delivery scope, not a product functional requirement. |
| p.2 (Sec 1 Problem Statement) | Proof requirement: prove the design meets the stated non-functional requirements | Hackathon validation/defence deliverable requirement, not a separate runtime functional requirement (referenced in NFR-SCA-03 and Phase 5). |
| p.2 (Sec 2) | Design trade-off prompt for shared vs separate gig model | Hackathon evaluation guidance, not a requirement. |
| p.2 (Sec 2 Core Workflows Note) | Decision and justification requirement: decide which reference workflows are central vs secondary to the schema and justify the choice | Hackathon design-justification deliverable, not a runtime functional requirement. |
| p.2 (Sec 3 Rules) | Documentation requirements for privilege enforcement ("describe where and how") and employer sub-role extension plan ("explain how you would extend it later") | Captured in business rules BR-07 and BR-21 (former BR-49 and BR-48 merged); design-documentation deliverable text not duplicated separately here. |
| p.3 (Sec 4 Tier 3) | Optional stretch coverage: salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, feature flags | Explicitly optional and not assigned to any module (see BR-47 and GAP-48). |
| p.3 (Sec 4) | Competitive coverage benchmark instructions | Hackathon evaluation task, not a system requirement. |
| p.4 (Sec 5 RG1, RG5, RG8) | Detailed SQL naming conventions, nullability documentation guidance, and physical object naming rules | Physical database design standards (later design step), except where captured as business rules (e.g. BR-42, BR-44, BR-45). |
| p.5 (Sec 6) | Panel-reviewed 5-column integration boundary table (Data Ownership, Stored vs. Referenced, Failure Behavior, Idempotency, Audit) for all 9 external boundaries | Design-documentation deliverable reviewed at the panel; participant decisions for missing columns are tracked in GAP-18. |
| p.5 (Sec 6) | Minimum recommended participant laptop hardware specification (RAM, CPU, SSD, Docker) | Development environment specification, not a product requirement. |
| p.5 (Sec 6) | Extrapolation model requirement: measure at laptop scale and project to full scale using a stated model (e.g. index size growth, buffer cache hit ratio, query plan changes), identifying which query degrades first and why | Hackathon performance-validation deliverable requirement, not a runtime product functional or business requirement (referenced in NFR-SCA-03 Note). |
| p.5 (Sec 6) | Synthetic data generator deliverable producing data that respects the schema, identified data-quality issues, and stated distributions | Hackathon seeding deliverable requirement, not a runtime product functional or business requirement. |
| p.6 (Sec 7 Modules / Optional stretch coverage) | Single-owner rule (every Sec 4 item owned by one module) and Tier 3 separate-module/justification rule | Captured as business rules BR-46 and BR-47; prose-vs-list discrepancy ("two further items" vs 5 Tier 3 items) logged in GAP-48. |
| p.7–11 (Sec 7) | Detailed milestone task checklists (B1–B82) except where they specify rules, conflicts, or missing references | Delivery schedule / project plan. |
| p.10 (Phase 4 B57) | High-volume write path requirement for notification deliveries | Physical design / implementation deliverable requirement for MOD-10, not a standalone user-facing functional requirement. |
| p.10 (Phase 4 B58) | Slowly changing dimension (SCD) keys and aggregate refresh rules for analytics layer and reporting marts | Physical analytical schema deliverable requirement for MOD-11, not a standalone user-facing functional requirement. |
| p.11 (Phase 5 B73) | Partitioning strategy for the application and notification tables | Physical storage / performance-tuning deliverable requirement, not a standalone user-facing functional requirement. |
| p.12 | "Good luck" closing message | Non-requirement closing text. |

## 8. Words and short forms

| Term | Meaning in this project |
| --- | --- |
| TPO | Placement Officer (Training and Placement Officer) actor. |
| OSG | Output Schema Graph, the structured template used for this requirement analysis. |
| RG | Rule group in Section 5 (Data Standards and Domain Rules). |
| E.164 | International public telecommunication numbering format with country code for phone numbers. |
| UTF-8 | Character encoding required end to end for all stored text. |
| RTO | Recovery Time Objective, referenced in B80 (value missing because Section 10 is absent). |
| KPI | Key Performance Indicator, referenced in Analytics layer (list missing because Section 8 is absent). |
| ETL | Extract, Transform, and Load (out of scope for the hackathon, noted as a separate requirement). |
| UI | User interface (building the UI is out of scope, though multilingual UI data support is in scope). |
| Tier 1 / Tier 2 / Tier 3 | Data domain priority tiers in Section 4: Mandatory (Tier 1), Expected (Tier 2), Optional (Tier 3). |
| RBAC | Role-based access control; referenced in role/access-control enforcement and inferred role definitions. |
| RPO | Recovery Point Objective; maximum acceptable data loss (in time), noted as not stated alongside RTO in NFR-SEC-06 and GAP-28. |
| UTC | Coordinated Universal Time; required storage standard for all timestamp columns (p.4 Sec 5 RG3). |
| SLA | Service Level Agreement; target threshold referenced as missing for response time and availability (NFR-SCA-05, NFR-SCA-06). |
| WCAG | Accessibility conformance level standard referenced as not stated in NFR-UX-02 and GAP-30. |
| DPDP | Data protection law example mentioned in GAP-23 as an unstated applicable regulation (NFR-CMP-01). |
| GDPR | Data protection law example mentioned in GAP-23 as an unstated applicable regulation (NFR-CMP-01). |
| PCI | Payment card/financial compliance standard example mentioned in GAP-23 as an unstated applicable regulation (NFR-CMP-01). |
| OTP | One-time password sign-in method noted as not stated in NFR-SEC-01. |
| SSO | Single sign-on method noted as not stated in NFR-SEC-01. |
| MFA | Multi-factor authentication method noted as not stated in NFR-SEC-01. |
| FAQ | Frequently Asked Questions; managed alongside support tickets in FEA-28, WF-10, and ENT-41. |
| p50/p95/p99 | Latency percentile metrics (50th, 95th, and 99th percentile) required for baseline query measurement in p.11 (B70). |
| TGL | Tag/handle appearing in the OSG version identifier (Dec 29, 2026 (@TGL)) in Section 1. |
| idempotency | Property ensuring duplicate external events are prevented; required decision for every integration boundary in p.5 (Sec 6). |
| append-only | Record storage rule permitting inserts only, prohibiting updates or deletes by application users (used for audit records, ledgers, download history, and view history). |
| AC | Acceptance Criterion; testable condition defining when a functional requirement is satisfied. |
| UUID | Universally Unique Identifier; example surrogate primary key type referenced in p.4 (Sec 5 RG2). |
| SMS | Short Message Service; one of the external notification delivery channels in p.5 (Sec 6). |
| SQL | Structured Query Language; standard database language referenced in physical naming and rule descriptions. |
| DB | Database; used in backlog items such as "Identify and fix the DB provider" (p.7 B1). |
| CPU | Central Processing Unit; laptop specification metric (8 CPU cores) in p.5 (Sec 6). |
| RAM | Random Access Memory; laptop specification metric (16 GB / 32 GB recommended) in p.5 (Sec 6). |
| SSD | Solid State Drive; laptop storage specification metric (512 GB free SSD space) in p.5 (Sec 6). |
| star schema | Analytical dimensional data model with fact and dimension tables required for the Analytics layer (p.6 Sec 7). |
| surrogate primary key | System-generated unique key (e.g. 64-bit integer or UUID) required on every entity table instead of a natural key (p.4 Sec 5 RG2). |
| natural key | Real-world identifier (such as a national ID or source record ID) kept as a unique constraint rather than as the primary key (p.4 Sec 5 RG2). |
| exclusion rule | Database constraint preventing overlapping ranges (such as subscription periods for the same licence) where supported by the engine (p.4 Sec 5 RG10). |
| soft-deleted / hard-deleted | Entity lifecycle classifications: soft-deleted entities keep a deleted_at column and are excluded from default queries; hard-deleted entities are permanently removed (p.4 Sec 5 RG4). |
| effective-dated | Record tracking validity across time via start/end dates, required for recruiter-to-organisation mapping (p.8 B34). |
| tokenisation | Sensitive-data protection technique replacing raw sensitive values (e.g. national identity numbers) with a non-sensitive token (p.4 Sec 5 RG6, p.5 Sec 6). |
| one-way bidding | Gig marketplace rule where gig workers apply to gig requests and requesters accept or reject; bids do not flow in both directions (p.2 Sec 2). |
| SCD | Slowly Changing Dimension; analytical dimensional modelling pattern for tracking changes to dimension attributes over time (p.10 B58). |
| PDF | Portable Document Format; file format of the source hackathon docket (Talentra-Database-Design-Hackathon-Docket.pdf). |
| IT | Information Technology; referenced in professional staffing roles covering white-collar IT and non-IT contract roles (p.2 Sec 2, FR-31). |
| A/AA/AAA | WCAG accessibility conformance levels referenced as not stated in GAP-30 (NFR-UX-02). |
| masking | Sensitive-data protection technique concealing or obfuscating parts of a value when displayed or queried, listed alongside encryption and tokenisation (p.4 Sec 5 RG6, p.11 B75–B77). |
| sentinel value | Placeholder value (such as zero, "NA", or an empty string) prohibited from representing "missing" data (p.4 Sec 5 RG5, BR-45). |
| enumeration | Fixed set of allowed values that must be stored in a lookup table rather than as free text (p.4 Sec 5 RG3, FR-01). |
| lookup table | Reference table storing a code, display name per supported UI language, active flag, and sort order for enumerations and master data (p.4 Sec 5 RG3, ENT-19). |
| foreign key | Database column referencing the primary key of another table, enforced by a constraint with stated update and delete behaviour (p.4 Sec 5 RG2, BR-25). |
| check constraint | Database constraint validating row values against a Boolean rule, such as end date not earlier than start date or positive integer limits (p.4 Sec 5 RG2, RG9). |
| fixed-precision decimal | Exact numeric data type required for money, percentage, and ratio columns instead of floating point (p.4 Sec 5 RG3, BR-32, BR-33). |
| partitioning | Physical database table-splitting technique required as a strategy for high-volume application and notification tables (p.11 B73). |
| reporting mart | Analytical subject-area data store built over the star schema dimensions, facts, and KPI aggregates in MOD-11 (p.6 Sec 7, p.10 B49). |
| buffer cache hit ratio | Database memory performance metric referenced in the full-scale extrapolation model guidance (p.5 Sec 6). |
| query plan | Database engine execution plan used to evaluate query performance and project degradation at full scale (p.5 Sec 6, p.11 B65). |
| threat model | Security analysis identifying threats and controls (access control, audit trail, password hashing, session controls) required in p.11 (B78, B81). |
| multi-tenancy | Architecture supporting multiple isolated employer/client organisations or accounts on a shared platform (inferred in NFR-MT-01 to NFR-MT-05). |
| data dictionary | Catalogue documenting every table and column in the schema, including its RG6 sensitive data classification tag (p.4 Sec 5 RG6, BR-40). |

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-12-30 | First version | 201 items added (171 STATED, 14 INFERRED, 16 CONFLICTING); 35 gaps logged | Initial OSG requirement analysis from Talentra-Database-Design-Hackathon-Docket.pdf | Gemini Helium (Medium), final_v1.0 |
| 1.1 | 2026-12-30 | Applied all Prompt 3 Round 1 (Parts C and D) fixes: added 6 job-category FRs (FR-30 to FR-35) and 20 Sec 5 rule BRs (BR-22 to BR-41); documented Sec 6 extrapolation model and synthetic data generator in Sec 7; fixed FR-10 citation, ENT-05 purpose, ENT-19/20 Data source, FR-06/FEA-06/Permissions, FR-29 AC, WF-01 login and CONFLICTING status, FEA-04/FR-04/ENT-10 CONFLICTING status, NFR-SCA-01 NOT STATED, ENT-40 Sensitivity Personal, NFR-SEC-03 encryption requirement; added ACT-20 Gig worker; tightened FR ACs and NFR-CMP-06; added WF-03/04/09/10 exception gap links; added ENT-35 and ENT-07 relationships; added GAP-36 to GAP-44; added 16 glossary terms; recounted Sec 2 | +27 items (+6 FR, +1 ACT, +20 BR; net 228 total: 193 STATED, 15 INFERRED, 20 CONFLICTING); +9 gaps (44 total); +16 glossary terms; +3 relationships; +2 permission rows | Prompt 3 Round 1 Parts C & D fixes | Gemini Helium (Medium), final_v1.1 |
| 1.2 | 2026-12-31 | Applied all Prompt 3 Round 2 (Parts C and D) fixes: fixed ACT-03 Goal, ENT-02 citation/attributes, FEA-12, ACT-14 Note, BR-17 exception/note, NFR-SEC-03 contact details, ENT-36 Data source; re-tagged MOD-02/05/07/09, FEA-08, FR-08 as CONFLICTING; added ROL-10 Gig worker and reassigned FEA-15/16 from ROL-05; added BR-42 to BR-49; tightened FR-02/06/08/26/29 ACs; added ENT-44 to ENT-48 with F5.3 relationships and Section 5 links; added GAP-45 to GAP-50 and updated GAP-36/37; clarified WF-03/04/08.2/09/10 step exceptions; added Sec 1/2/3/7/B57/B58/B73 items to Sec 7; added 16 glossary terms; removed stray draft line; recounted Sec 2 | +14 items (+1 ROL, +8 BR, +5 ENT; net 242 total: 199 STATED, 16 INFERRED, 27 CONFLICTING); +6 gaps (50 total); +16 glossary terms (42 total); +5 relationships; 6 existing items re-tagged CONFLICTING | Prompt 3 Round 2 Parts C & D fixes | Gemini Helium (Medium), final_v1.2 |
| 1.3 | 2026-12-31 | Applied remaining Prompt 3 Round 3 (Parts C and D) fixes: fixed FR-06 unstated attributes and wording (referral tracking), set FEA-06 Status CONFLICTING (GAP-43), re-tagged MOD-03 CONFLICTING and noted MOD-08 conflict with new GAP-51 (consultant openness dual ownership); rewrote FR-02, FR-26, and FR-29 ACs; updated ENT-24 and ENT-36 Notes to explain mixed internal/external origin; added ENT-49 (Revocation event) and ENT-50 (Identity verification outcome and token) with F5.3 relationships; updated Sec 5 Links (FEA-06 adds ENT-09 & ENT-33; FEA-10 adds ENT-50; FEA-20 adds ENT-49; FEA-23..25 link to BRQ-01 & BRQ-04; removed merged BR-48/49 refs); merged duplicate BR-48 into BR-21 and BR-49 into BR-07 (IDs not reused); removed fabricated RGx.y sub-numbers from BR-23..26, BR-38, BR-39, BR-41; added p.4 RG6 definitions to BR-40; added live external services out-of-scope note and p.5 5-column integration boundary table note to Sec 7; added 18 missing glossary terms to Sec 8 (60 total); recounted Sec 2 | Net 0 items (-2 merged BRs: BR-48 -> BR-21, BR-49 -> BR-07; +2 ENTs: ENT-49, ENT-50; net 242 total: 197 STATED, 16 INFERRED, 29 CONFLICTING); +1 gap (51 total: GAP-51); +4 F5.3 relationships; +18 glossary terms (60 total); 2 existing items re-tagged CONFLICTING (MOD-03, FEA-06) | Prompt 3 Round 3 Parts C & D polish | Gemini Helium (Medium), final_v1.3 (Round 4 polish) |
