# Stakeholders, Personas and Roles: Output Schema Graph (OSG)

Version 1.0 · Date: 2026-12-31 · Filled Phase 2 OSG (`phase2_trial_1`).

---

## 1. Document details

| Detail | Value |
|---|---|
| Project | Talentra |
| Phase | Stage 1 (Discover) · Phase 2 (Stakeholders, Personas and Roles) |
| Source documents | Talentra-Database-Design-Hackathon-Docket.pdf (version: NOT STATED, date: NOT STATED; see GAP-14); 5 Requirement Analysis Docket - Talentra v1.2.docx (v1.2 PROVISIONAL, 2026-12-31) |
| OSG version used | Version 1.0 · Date: 2026-12-31 |
| Prepared by | Gemini Helium (Medium), phase2_trial_1 |
| Reviewed by | NOT REVIEWED |
| Document version | 1.0 |

---

## 2. Stakeholders, Personas and Roles in numbers

Talentra serves Northbridge Workforce Systems, candidates, gig workers, employers, recruiters, consultants, placement officers (TPOs), and platform/account administrators, integrating with nine external systems and one inferred data-retention scheduled job. Access is governed by 10 inferred RBAC roles enforced in the database or access layer—with company scoping for recruiters, consultant-openness scoping for consultants, candidate blocking rules, one-way gig bidding, non-overlapping gig windows, licence device limits, and append-only audit/ledger/history controls. The biggest open gaps are unstated goals, scopes, and exact permissions for Super Admin, Admin, Account Admin, Guest, and TPO; missing escalation/audit owners for restrictions; unstated failure/outage impacts for external boundaries; and the conflict between mandatory blocking rules and Tier 2 priority classification.

| ID | Count | Number |
|---|---|---|
| Q1 | Stakeholders (STK) | 8 |
| Q2 | Person Actors (ACT Person) | 10 |
| Q3 | External System Actors (ACT External) | 9 |
| Q4 | Scheduled Job Actors (ACT Job) | 1 |
| Q5 | Total Actors (Q2 + Q3 + Q4) | 20 |
| Q6 | Edge & System Actor Profiles (EDG) | 10 |
| Q7 | Roles (ROL) | 10 |
| Q8 | Role-Permission rows (G2) | 53 |
| Q9 | Restrictions & Escalation rules (RST) | 11 |
| Q10 | Total core items (Q1 + Q5 + Q6 + Q7 + Q9) | 59 |
| Q11 | Core items STATED | 44 |
| Q12 | Core items INFERRED | 14 |
| Q13 | Core items CONFLICTING | 1 |
| Q14 | Open gaps (GAP) | 16 |

---

## 3. Group A: People, Systems and Personas

### 3.1 Stakeholders (P1)

| ID | Stakeholder | Type | Interest / concern | Influence | Key expectations | Review / comm. need | Status | Source | Note |
|---|---|---|---|---|---|---|---|---|---|
| STK-01 | Northbridge Workforce Systems | Internal | Consolidate inconsistent legacy systems, improve candidate retention, achieve single hiring pipeline view, and support gig as primary revenue category at 10M-profile scale | NOT STATED | Unified operational and analytical database proven against stated NFRs and Section 5 standards | NOT STATED | STATED | Docket p.1, p.2 (Sec 1, 2); P1 STK-01 | Operating company and hackathon sponsor. Influence and review/comm. need not stated (GAP-05). |
| STK-02 | Candidates | End user | Profile building, resume creation, self-assessment, job search, application tracking, privacy/blocking controls | NOT STATED | Secure personal data handling, accurate job search/pipeline status, ability to block parties | NOT STATED | STATED | Docket p.2 (Sec 1, 2, 3); P1 STK-02 | Permanent and temporary candidates. Influence and review/comm. need not stated (GAP-05). |
| STK-03 | Employers | End user | Organisation registration/verification, posting job requirements and gig requests, managing applicants, consultants, wallets, and gig ratings | NOT STATED | Reliable pipeline, verified hiring demand, accurate wallet/credit accounting, one-way gig bidding | NOT STATED | STATED | Docket p.2 (Sec 1, 2); P1 STK-03 | Also referred to as requester in gig workflows. Influence and review/comm. need not stated (GAP-05). |
| STK-04 | Recruiters | End user | Viewing/acting on assigned company job requirements, candidate sourcing, bulk outreach, and profile downloads | NOT STATED | Company-scoped access to requirements and compliant candidate contact/outreach | NOT STATED | STATED | Docket p.2 (Sec 1, 2, 3); P1 STK-04 | Staffing/company recruiters. Influence and review/comm. need not stated (GAP-05). |
| STK-05 | Consultants | External | Requesting to source and work on job requirements open to consultants | NOT STATED | Clear visibility of consultant-open requirements and acceptance/decline decisions | NOT STATED | STATED | Docket p.2 (Sec 1, 2, 3); P1 STK-05 | Freelance recruiters in the consultant marketplace. Influence and review/comm. need not stated (GAP-05). |
| STK-06 | Placement officers | External | Campus and fresher hiring placement stakeholder | NOT STATED | NOT STATED | NOT STATED | STATED | Docket p.2 (Sec 1, 3); P1 STK-06 | Detailed expectations, influence, and comm. need not stated (GAP-04, GAP-05). |
| STK-07 | Administrators | Governance | Platform and account administration, access enforcement, auditability, licences/devices | NOT STATED | Role enforcement in DB/access layer, append-only audit trail, session/licence limits | NOT STATED | STATED | Docket p.2 (Sec 1, 3), p.3 (Sec 4); P1 STK-07 | Covers platform and account administrators. Influence and review/comm. need not stated (GAP-05). |
| STK-08 | Gig workers | End user | Separate gig profile, availability, service offerings, charge rates, and applying to gig requests | NOT STATED | Separate profile from permanent/temporary candidates, non-overlapping assignments, external earnings reconciliation | NOT STATED | INFERRED | Docket p.2 (Sec 2), p.3 (Sec 4); P1 STK-08 | Mentioned separately under Gig Work with a distinct profile, though omitted from Sec 1 stakeholder list (GAP-02). |

### 3.2 Actors and Personas (P2)

| ID | Actor / Persona | Actor type | Roles held | Primary goal | Frequency of use | Core tasks / touchpoints | Pain points & constraints | Status | Source | Note |
|---|---|---|---|---|---|---|---|---|---|---|
| ACT-01 | Super Admin | Person | ROL-01 | NOT STATED | NOT STATED | NOT STATED | NOT STATED | STATED | Docket p.2 (Sec 3); P1 ACT-01 | Exact goals, tasks, and frequency not stated (GAP-04, GAP-06). |
| ACT-02 | Admin | Person | ROL-02 | NOT STATED | NOT STATED | NOT STATED | NOT STATED | STATED | Docket p.2 (Sec 3); P1 ACT-02 | Exact goals, tasks, and frequency not stated (GAP-04, GAP-06). |
| ACT-03 | Account Admin | Person | ROL-03 | NOT STATED | NOT STATED | Linked to Account and organisation domain (account profiles, account admins, hierarchy, licences/devices) | NOT STATED | STATED | Docket p.2 (Sec 3), p.3 (Sec 4); P1 ACT-03 | Exact goals and frequency not stated (GAP-04, GAP-06). |
| ACT-04 | Guest | Person | ROL-04 | NOT STATED | NOT STATED | NOT STATED | NOT STATED | STATED | Docket p.2 (Sec 3); P1 ACT-04 | Exact goals, permissions, and frequency not stated (GAP-04, GAP-06). |
| ACT-05 | Candidate | Person | ROL-05 | Register, log in, build profile and resume, self-assess, search and apply for jobs, block parties | NOT STATED | Registration, login, profile building, resume creation, self-assessment, job search/application/tracking, blocking, alerts, support tickets | Legacy retention on existing channels is low; blocked parties must not see candidate; personal data protection | STATED | Docket p.2 (Sec 1, 2, 3); P1 ACT-05 | Permanent and temporary candidates only; gig workers are ACT-20. Frequency not stated (GAP-06). |
| ACT-06 | Employer | Person | ROL-06 | Register/verify organisation, post jobs/gigs, manage applications/consultants, recharge wallet, rate gigs | NOT STATED | Org registration & verification, job/questionnaire/gig posting, accept/reject gig apps & consultant requests, wallet recharge, favourites/blacklists, ratings | Employer sub-roles excluded in v1; no direct internal gig fulfilment | STATED | Docket p.2 (Sec 2, 3); P1 ACT-06 | Also referred to as requester in gig workflows. Frequency not stated (GAP-06). |
| ACT-07 | Recruiter | Person | ROL-07 | View/act on assigned company job requirements, source candidates, bulk outreach, download profiles | NOT STATED | Candidate sourcing, bulk outreach, shortlist/bookmark history, profile downloads (consuming credits) | Restricted to assigned company requirements only; cannot register candidates on their behalf; excluded from seeing blocking candidates | STATED | Docket p.2 (Sec 2, 3), p.3 (Sec 4); P1 ACT-07 | Frequency not stated (GAP-06). |
| ACT-08 | Consultant | Person | ROL-08 | Request to source and work on job requirements open to consultants | NOT STATED | Submit sourcing requests for consultant-open jobs, source candidates, manage shortlists | Restricted to jobs open to consultants; excluded from seeing blocking candidates | STATED | Docket p.2 (Sec 2, 3), p.3 (Sec 4); P1 ACT-08 | Freelance recruiter in consultant marketplace. Frequency not stated (GAP-06). |
| ACT-09 | Placement Officer (TPO) | Person | ROL-09 | NOT STATED | NOT STATED | NOT STATED | NOT STATED | STATED | Docket p.2 (Sec 3); P1 ACT-09 | Exact goals, tasks, and frequency not stated (GAP-04, GAP-06). |
| ACT-10 | Payment gateway | External system | NOT APPLICABLE | Process payment transactions and return status/references | NOT STATED | Receive payment orders; return status, references, and amounts | Must not store card or bank data in Talentra; outage/idempotency rules NOT STATED | STATED | Docket p.5 (Sec 6); P1 ACT-10 | See EDG-01 and GAP-11. |
| ACT-11 | Identity verification service | External system | NOT APPLICABLE | Perform national identity checks and return verification outcome/token | NOT STATED | Identity verification lookup and token return | Must not store raw identity numbers in clear text; outage/idempotency rules NOT STATED | STATED | Docket p.5 (Sec 6); P1 ACT-11 | See EDG-02 and GAP-11. |
| ACT-12 | Company registration and tax verification service | External system | NOT APPLICABLE | Verify employer registration and tax identifiers | NOT STATED | Lookup registration/tax IDs and return verification status | Outage/idempotency rules NOT STATED | STATED | Docket p.5 (Sec 6); P1 ACT-12 | See EDG-03 and GAP-11. |
| ACT-13 | Gig fulfilment system | External system | NOT APPLICABLE | Execute gig fulfilment and provide reconciled status and earnings | NOT STATED | Receive accepted gig handoff ref; return reconciled assignment status and earnings figures | Talentra does not run fulfilment itself; outage/idempotency rules NOT STATED | STATED | Docket p.2 (Sec 2), p.5 (Sec 6); P1 ACT-13 | See EDG-04 and GAP-11. |
| ACT-14 | Legacy job and candidate systems | External system | NOT APPLICABLE | Provide migration and periodic sync data | NOT STATED | Source legacy job requirements, candidate profiles, and applications for sync/migration | Inconsistent formats across legacy systems; sync direction & conflict rules NOT STATED | STATED | Docket p.2 (Sec 1), p.5 (Sec 6); P1 ACT-14 | See EDG-05 and GAP-11. |
| ACT-15 | Messaging and notification providers | External system | NOT APPLICABLE | Deliver email, SMS, and messaging app notifications | NOT STATED | Outbound alert/notification dispatch; return delivery status | Do not store message bodies longer than required for audit (max length NOT STATED) | STATED | Docket p.5 (Sec 6); P1 ACT-15 | See EDG-06, GAP-11, GAP-16. |
| ACT-16 | Social sharing platform | External system | NOT APPLICABLE | Receive outbound share links | NOT STATED | Outbound link sharing and share-event recording | Stores share events only, not external post content | STATED | Docket p.5 (Sec 6); P1 ACT-16 | See EDG-07 and GAP-11. |
| ACT-17 | Mapping and geolocation service | External system | NOT APPLICABLE | Provide optional coordinates and place references | NOT STATED | Optional latitude/longitude and place reference lookup | Treat as optional boundary | STATED | Docket p.5 (Sec 6); P1 ACT-17 | See EDG-08 and GAP-11. |
| ACT-18 | Company review and salary data provider | External system | NOT APPLICABLE | Provide reference company review and salary benchmark data | NOT STATED | Refresh reference data with source attribution and refresh date | Reference only | STATED | Docket p.5 (Sec 6); P1 ACT-18 | See EDG-09 and GAP-11. |
| ACT-19 | Data retention scheduler | Scheduled job | NOT APPLICABLE | Enforce candidate data retention, inactivity cleanup, and deletion-on-request rules | NOT STATED | Scheduled retention/deletion sweep across candidate data entities | Exact retention durations (months/years) NOT STATED | INFERRED | Docket p.4 (Sec 5 RG4); P1 ACT-19 | Source states retention rules are implemented in the schema or in a scheduled process. See EDG-10. |
| ACT-20 | Gig worker | Person | ROL-10 | Maintain separate gig worker profile, availability, service offerings, and charge rates; apply to gig requests (one-way) | NOT STATED | Build gig worker profile, list availability/rates/projects, apply to gig requests | One-way bidding only; no overlapping gig assignment windows; omitted from Sec 3 actors list | INFERRED | Docket p.2 (Sec 2), p.3 (Sec 4); P1 ACT-20 | Linked to inferred ROL-10 (GAP-02, GAP-03). Frequency not stated (GAP-06). |

### 3.3 Edge and System Actors (P3)

| ID | Actor / System | Category | Trigger / interaction event | Data exchanged / read | Failure / outage impact | Status | Source | Note |
|---|---|---|---|---|---|---|---|---|
| EDG-01 | Payment gateway | External provider | Wallet recharge, subscription payment, or refund order | Transaction references, payment status, amounts (no card/bank data) | NOT STATED | STATED | Docket p.5 (Sec 6); P1 ACT-10 | Failure behaviour, ownership, idempotency, and audit are participant decisions (GAP-11). |
| EDG-02 | Identity verification service | External provider | National identity check request | Verification outcome and token (no raw identity numbers in clear text) | NOT STATED | STATED | Docket p.5 (Sec 6); P1 ACT-11 | Failure behaviour, ownership, idempotency, and audit are participant decisions (GAP-11). |
| EDG-03 | Company registration and tax verification service | External provider | Employer/client registration verification | Verification status and lookup identifiers | NOT STATED | STATED | Docket p.5 (Sec 6); P1 ACT-12 | Failure behaviour, ownership, idempotency, and audit are participant decisions (GAP-11). |
| EDG-04 | Gig fulfilment system | External provider | Accepted gig application handoff and status/earnings reconciliation | Handoff reference, assignment status, reconciled earnings (estimated, total, projected) | NOT STATED | STATED | Docket p.2 (Sec 2), p.5 (Sec 6); P1 ACT-13 | Failure behaviour, ownership, idempotency, and audit are participant decisions (GAP-11). |
| EDG-05 | Legacy job and candidate systems | External provider | Initial migration and periodic sync | Job requirements, candidate profiles, applications | NOT STATED | STATED | Docket p.5 (Sec 6); P1 ACT-14 | Sync direction, conflict rule, outage impact, idempotency, and audit NOT STATED (GAP-11). |
| EDG-06 | Messaging and notification providers | External provider | Notification or job alert dispatch event | Delivery status, preferences, limited audit body (max length NOT STATED) | NOT STATED | STATED | Docket p.5 (Sec 6); P1 ACT-15 | Failure behaviour, idempotency, audit, and max body length NOT STATED (GAP-11, GAP-16). |
| EDG-07 | Social sharing platform | External provider | Outbound share event initiated by user | Outbound share links and share events (no external post content) | NOT STATED | STATED | Docket p.5 (Sec 6); P1 ACT-16 | Failure behaviour, idempotency, and audit NOT STATED (GAP-11). |
| EDG-08 | Mapping and geolocation service | External provider | Optional location/coordinate lookup | Coordinates (latitude/longitude) and place references | NOT STATED | STATED | Docket p.5 (Sec 6); P1 ACT-17 | Explicitly marked optional; outage impact NOT STATED (GAP-11). |
| EDG-09 | Company review and salary data provider | External provider | Periodic reference data refresh | Reference review/salary data with source attribution and refresh date | NOT STATED | STATED | Docket p.5 (Sec 6); P1 ACT-18 | Reference only; outage impact NOT STATED (GAP-11). |
| EDG-10 | Data retention scheduler | Scheduled job | Periodic retention / inactivity / deletion-on-request trigger | Candidate data records subject to retention rules | NOT STATED | INFERRED | Docket p.4 (Sec 5 RG4); P1 ACT-19 | Inferred from RG4 ("in the schema or in a scheduled process"). |

---

## 4. Group B: Roles, Permissions and Governance

### 4.1 Roles and Hierarchy (G1)

| ID | Role | Scope | Parent / inherits | Sub-role exclusion note | Auth / session constraint | Licence / device limit rule | Status | Source | Note |
|---|---|---|---|---|---|---|---|---|---|
| ROL-01 | Super Admin | Whole system | None | NOT APPLICABLE | Password hashing referenced in threat model; OTP/SSO/MFA NOT STATED; session tracks device id, start, last activity, end | NOT STATED | INFERRED | Docket p.2 (Sec 3), p.4 (RG9), p.11 (B78); P1 ROL-01 | Source lists Super Admin as an actor; role entry inferred because RBAC is required. Hierarchy and licence rules NOT STATED (GAP-07, GAP-09, GAP-10). |
| ROL-02 | Admin | Whole system | None | NOT APPLICABLE | Password hashing referenced in threat model; OTP/SSO/MFA NOT STATED; session tracks device id, start, last activity, end | NOT STATED | INFERRED | Docket p.2 (Sec 3), p.4 (RG9), p.11 (B78); P1 ROL-02 | Role inferred for RBAC. Hierarchy and licence rules NOT STATED (GAP-07, GAP-09, GAP-10). |
| ROL-03 | Account Admin | Organisation | None | NOT APPLICABLE | Password hashing referenced in threat model; OTP/SSO/MFA NOT STATED; session tracks device id, start, last activity, end | Subject to positive-integer max users & max devices per user; active sessions cannot exceed limit (numeric values NOT STATED) | INFERRED | Docket p.2 (Sec 3), p.3 (Sec 4), p.4 (RG9); P1 ROL-03 | Role inferred for RBAC. Exact duties and numeric licence limits NOT STATED (GAP-04, GAP-09). |
| ROL-04 | Guest | Self-only | None | NOT APPLICABLE | NOT APPLICABLE | NOT APPLICABLE | INFERRED | Docket p.2 (Sec 3); P1 ROL-04 | Unauthenticated/public role inferred for RBAC. Exact scope and permissions NOT STATED (GAP-04). |
| ROL-05 | Candidate | Self-only | None | NOT APPLICABLE | Password hashing referenced in threat model; OTP/SSO/MFA NOT STATED; session tracks device id, start, last activity, end | NOT STATED | INFERRED | Docket p.2 (Sec 2, 3), p.4 (RG9); P1 ROL-05 | Role inferred for RBAC. Licence applicability NOT STATED (GAP-09). |
| ROL-06 | Employer | Organisation | None | Sub-roles inside an employer organisation (e.g. posting, interviewing, pipeline) are explicitly out of scope for this version; design must explain how to extend later (BR-21, BR-48). | Password hashing referenced in threat model; OTP/SSO/MFA NOT STATED; session tracks device id, start, last activity, end | Subject to positive-integer max users & max devices per user; active sessions cannot exceed limit (numeric values NOT STATED) | INFERRED | Docket p.2 (Sec 2, 3), p.4 (RG9); P1 ROL-06 | Role inferred for RBAC. Hierarchy and numeric licence limits NOT STATED (GAP-07, GAP-09). |
| ROL-07 | Recruiter | Organisation | None | NOT APPLICABLE | Password hashing referenced in threat model; OTP/SSO/MFA NOT STATED; session tracks device id, start, last activity, end | Subject to positive-integer max users & max devices per user; active sessions cannot exceed limit (numeric values NOT STATED) | INFERRED | Docket p.2 (Sec 2, 3), p.4 (RG9); P1 ROL-07 | Scoped to assigned company only (BR-08). Numeric licence limits NOT STATED (GAP-09). |
| ROL-08 | Consultant | Consultant-open | None | NOT APPLICABLE | Password hashing referenced in threat model; OTP/SSO/MFA NOT STATED; session tracks device id, start, last activity, end | NOT STATED | INFERRED | Docket p.2 (Sec 2, 3), p.4 (RG9); P1 ROL-08 | Scoped to jobs open to consultants only (BR-09). Licence applicability NOT STATED (GAP-09). |
| ROL-09 | Placement Officer (TPO) | NOT STATED | None | NOT APPLICABLE | Password hashing referenced in threat model; OTP/SSO/MFA NOT STATED; session tracks device id, start, last activity, end | NOT STATED | INFERRED | Docket p.2 (Sec 3), p.4 (RG9); P1 ROL-09 | Role inferred for RBAC. Scope, duties, and permissions NOT STATED (GAP-04, GAP-08). |
| ROL-10 | Gig worker | Self-only | None | NOT APPLICABLE | Password hashing referenced in threat model; OTP/SSO/MFA NOT STATED; session tracks device id, start, last activity, end | NOT STATED | INFERRED | Docket p.2 (Sec 2), p.3 (Sec 4); P1 ROL-10 | Separate profile from permanent/temp candidates; omitted from Sec 3 actors list (GAP-02, GAP-03). |

### 4.2 Role-Permission Matrix (G2)

| Role | Module / Feature | Permission | Enforcement layer | Data / row scoping rule | Audit required | Status | Source | Note |
|---|---|---|---|---|---|---|---|---|
| ROL-01 | MOD-01 / FEA-01 | View, Create, Edit, Delete | Access layer | Whole system | Yes | INFERRED | Docket p.2 (Sec 3); P1 F2.5 | Exact matrix NOT STATED (GAP-04, GAP-15). |
| ROL-01 | MOD-01 / FEA-02 | View, Create, Edit, Delete | Access layer | Whole system | Yes | INFERRED | Docket p.2 (Sec 3); P1 F2.5 | Exact matrix NOT STATED (GAP-04, GAP-15). |
| ROL-01 | MOD-04 / FEA-10 | View, Create, Edit, Approve, Delete | Access layer | Whole system | Yes | INFERRED | Docket p.2 (Sec 3); P1 F2.5 | Exact matrix NOT STATED; sensitive identity/RBAC action. |
| ROL-01 | MOD-04 / FEA-11 | View | Database | Whole system; append-only (no update/delete) | Yes | STATED | Docket p.2 (Sec 3), p.4 (RG4); P1 F2.5 | Application users cannot update/delete audit trail. |
| ROL-01 | MOD-07 / FEA-19 | View, Create, Edit, Approve | Database | Whole system | Yes | INFERRED | Docket p.2 (Sec 3), p.4 (RG9); P1 F2.5 | Positive-integer licence limits enforced in DB. |
| ROL-01 | MOD-11 / FEA-29 | View | Access layer | Whole system | No | INFERRED | Docket p.2 (Sec 3), p.6 (Sec 7); P1 F2.5 | Exact matrix NOT STATED (GAP-04). |
| ROL-02 | MOD-04 / FEA-10 | View, Edit, Approve | Access layer | Whole system | Yes | INFERRED | Docket p.2 (Sec 3); P1 F2.5 | Exact matrix NOT STATED (GAP-04, GAP-15). |
| ROL-02 | MOD-04 / FEA-11 | View | Database | Whole system; append-only (no update/delete) | Yes | INFERRED | Docket p.2 (Sec 3), p.4 (RG4); P1 F2.5 | Exact matrix NOT STATED. |
| ROL-02 | MOD-05 / FEA-13 | View, Approve | Access layer | Whole system | Yes | INFERRED | Docket p.2 (Sec 3), p.3 (Sec 4); P1 F2.5 | Exact matrix NOT STATED. |
| ROL-02 | MOD-10 / FEA-28 | View, Create, Edit | Access layer | Whole system | No | INFERRED | Docket p.2 (Sec 2, 3); P1 F2.5 | Exact matrix NOT STATED. |
| ROL-03 | MOD-05 / FEA-13 | View, Edit | Access layer | Own organisation/account | Yes | INFERRED | Docket p.2 (Sec 3), p.3 (Sec 4); P1 F2.5 | Exact matrix NOT STATED. |
| ROL-03 | MOD-07 / FEA-19 | View, Edit | Database | Own account licence | Yes | INFERRED | Docket p.3 (Sec 4), p.4 (RG9); P1 F2.5 | Positive-integer licence limits enforced in DB. |
| ROL-03 | MOD-07 / FEA-20 | View, Delete | Database | Own account devices/sessions | Yes | INFERRED | Docket p.4 (RG9); P1 F2.5 | Revoking a device/session is an auditable action. |
| ROL-04 | MOD-03 / FEA-08 | View | Access layer | Published jobs only | No | INFERRED | Docket p.2 (Sec 3); P1 F2.5 | Guest permissions NOT STATED (GAP-04). |
| ROL-04 | MOD-10 / FEA-28 | View | Access layer | Public FAQs only | No | INFERRED | Docket p.2 (Sec 2, 3); P1 F2.5 | FAQs only; Guest permissions NOT STATED (GAP-04). |
| ROL-05 | MOD-02 / FEA-03 | View, Create, Edit | Access layer | Own candidate profile only | Yes | STATED | Docket p.2 (Sec 2); P1 F2.5 | Core candidate workflow. |
| ROL-05 | MOD-02 / FEA-04 | View, Create, Edit, Delete | Access layer | Own resume versions only | No | INFERRED | Docket p.2 (Sec 2); P1 F2.5 | Delete inferred; priority conflict tracked in P1 GAP-39. |
| ROL-05 | MOD-02 / FEA-05 | View, Create | Access layer | Own self-assessments only | No | STATED | Docket p.2 (Sec 2); P1 F2.5 | Priority conflict tracked in P1 GAP-09. |
| ROL-05 | MOD-02 / FEA-06 | View, Create | Access layer | Own enrolments, score, activity log, view history | No | INFERRED | Docket p.3 (Sec 4 Tier 2); P1 F2.5 | Inferred scoping to own candidate records. |
| ROL-05 | MOD-03 / FEA-08 | View | Access layer | Published jobs; own search history | No | STATED | Docket p.2 (Sec 2); P1 F2.5 | Core workflow; history tier conflict in P1 GAP-42. |
| ROL-05 | MOD-03 / FEA-09 | View, Create | Access layer | Own applications only | No | STATED | Docket p.2 (Sec 2); P1 F2.5 | Core workflow. |
| ROL-05 | MOD-04 / FEA-12 | View, Create, Delete | Database | Own blocking list entries | Yes | STATED | Docket p.2 (Sec 2, 3); P1 F2.5 | Enforces invisibility of blocking candidate (GAP-01). |
| ROL-05 | MOD-10 / FEA-26 | View, Edit | Access layer | Own preferences/privacy settings | No | STATED | Docket p.2 (Sec 2), p.3 (Sec 4); P1 F2.5 | User-owned preferences. |
| ROL-05 | MOD-10 / FEA-27 | View, Create | Access layer | Own posts, reactions, share events | No | INFERRED | Docket p.3 (Sec 4 Tier 2); P1 F2.5 | Tier 2 expected domain. |
| ROL-05 | MOD-10 / FEA-28 | View, Create | Access layer | Own support tickets; public FAQs | No | STATED | Docket p.2 (Sec 2); P1 F2.5 | Priority conflict tracked in P1 GAP-11. |
| ROL-06 | MOD-02 / FEA-06 | View, Create | Access layer | Own shortlist and bookmark history | No | STATED | Docket p.3 (Sec 4 Tier 2); P1 F2.5 | Employer shortlist/bookmark history. |
| ROL-06 | MOD-03 / FEA-07 | View, Create, Edit | Access layer | Own organisation job requirements | Yes | STATED | Docket p.2 (Sec 2); P1 F2.5 | Core workflow. |
| ROL-06 | MOD-03 / FEA-09 | View, Edit, Approve | Access layer | Applications to own org jobs | Yes | STATED | Docket p.2 (Sec 2), p.3 (Sec 4); P1 F2.5 | Pipeline transitions across 6 stages. |
| ROL-06 | MOD-05 / FEA-13 | View, Create, Edit | Access layer | Own organisation record | Yes | STATED | Docket p.2 (Sec 2); P1 F2.5 | Sensitive tax/registration identifiers. |
| ROL-06 | MOD-06 / FEA-14 | View, Create, Edit | Access layer | Own gig requests | No | STATED | Docket p.2 (Sec 2); P1 F2.5 | Fixed or rate-based pricing; valid date window. |
| ROL-06 | MOD-06 / FEA-16 | View, Approve | Access layer | Applications to own gig requests | Yes | STATED | Docket p.2 (Sec 2); P1 F2.5 | Accept/reject only (one-way bidding). |
| ROL-06 | MOD-06 / FEA-17 | View, Create, Edit, Delete | Access layer | Own favourite/blacklist gig worker lists | No | STATED | Docket p.2 (Sec 2); P1 F2.5 | Requester-maintained lists. |
| ROL-06 | MOD-06 / FEA-18 | View, Create | Access layer | Own gig handoff refs and ratings | Yes | STATED | Docket p.2 (Sec 2); P1 F2.5 | External fulfilment boundary. |
| ROL-06 | MOD-08 / FEA-21 | View, Approve | Access layer | Sourcing requests on own org jobs | Yes | STATED | Docket p.2 (Sec 2); P1 F2.5 | Accept or decline consultant sourcing request. |
| ROL-06 | MOD-08 / FEA-22 | View, Create | Access layer | Own org sourcing shortlists & outreach; excludes blocked candidates | Yes | STATED | Docket p.2 (Sec 2, 3); P1 F2.5 | Bulk outreach consumes credits. |
| ROL-06 | MOD-09 / FEA-23 | View, Create, Edit | Database | Own account subscription/licence | Yes | INFERRED | Docket p.3 (Sec 4), p.4 (RG10); P1 F2.5 | Non-overlapping subscription periods enforced in DB. |
| ROL-06 | MOD-09 / FEA-24 | View, Create | Database | Own wallet & append-only ledger | Yes | STATED | Docket p.2 (Sec 2), p.3 (Sec 4), p.4 (RG10); P1 F2.5 | Append-only wallet/payment ledgers. |
| ROL-06 | MOD-09 / FEA-25 | View, Create | Database | Own download history; append-only | Yes | STATED | Docket p.3 (Sec 4), p.4 (RG10); P1 F2.5 | Append-only download history with credit deduction. |
| ROL-06 | MOD-10 / FEA-26 | View, Edit | Access layer | Own preferences/privacy settings | No | STATED | Docket p.3 (Sec 4); P1 F2.5 | Notification/language/privacy preferences. |
| ROL-06 | MOD-10 / FEA-28 | View, Create | Access layer | Own support tickets; public FAQs | No | STATED | Docket p.2 (Sec 2); P1 F2.5 | Priority conflict tracked in P1 GAP-11. |
| ROL-07 | MOD-02 / FEA-06 | View, Create | Access layer | Own shortlist and bookmark history | No | STATED | Docket p.3 (Sec 4 Tier 2); P1 F2.5 | Recruiter shortlist/bookmark history. |
| ROL-07 | MOD-03 / FEA-07 | View | Database | Assigned company job requirements only | No | STATED | Docket p.2 (Sec 3), p.8 (B34); P1 F2.5 | Effective-dated company mapping (BR-08). |
| ROL-07 | MOD-03 / FEA-09 | View, Edit | Database | Applications for assigned company jobs only | Yes | INFERRED | Docket p.2 (Sec 3); P1 F2.5 | Assigned company scoping inferred for editing pipeline. |
| ROL-07 | MOD-08 / FEA-22 | View, Create | Database | Assigned company jobs; excludes blocked candidates | Yes | STATED | Docket p.2 (Sec 2, 3); P1 F2.5 | Cannot register candidates on their behalf (BR-11). |
| ROL-07 | MOD-09 / FEA-24 | Create | Database | Credit consumption on company wallet; append-only | Yes | STATED | Docket p.2 (Sec 2), p.4 (RG10); P1 F2.5 | Append-only ledger. |
| ROL-07 | MOD-09 / FEA-25 | View, Create | Database | Own download history; append-only | Yes | STATED | Docket p.3 (Sec 4), p.4 (RG10); P1 F2.5 | Append-only download history with credit deduction. |
| ROL-08 | MOD-03 / FEA-07 | View | Database | Job requirements open to consultants only | No | STATED | Docket p.2 (Sec 3), p.9 (B46); P1 F2.5 | Consultant-open scoping (BR-09). |
| ROL-08 | MOD-08 / FEA-21 | View, Create | Database | Job requirements open to consultants only | Yes | STATED | Docket p.2 (Sec 2, 3), p.9 (B46); P1 F2.5 | Submit sourcing request on consultant-open job. |
| ROL-08 | MOD-08 / FEA-22 | View, Create | Database | Consultant-open jobs; excludes blocked candidates | Yes | STATED | Docket p.2 (Sec 2, 3), p.9 (B46); P1 F2.5 | Excludes candidates who blocked the consultant (BR-10). |
| ROL-09 | MOD-03 / FEA-08 | View | Access layer | NOT STATED | No | INFERRED | Docket p.2 (Sec 3); P1 F2.5 | Exact TPO permissions and scope NOT STATED (GAP-04, GAP-08). |
| ROL-09 | MOD-03 / FEA-09 | View | Access layer | NOT STATED | No | INFERRED | Docket p.2 (Sec 3); P1 F2.5 | Exact TPO permissions and scope NOT STATED (GAP-04, GAP-08). |
| ROL-10 | MOD-06 / FEA-15 | View, Create, Edit | Access layer | Own gig worker profile only | No | INFERRED | Docket p.2 (Sec 2), p.3 (Sec 4); P1 F2.5 | Separate profile from permanent/temp candidate (GAP-03). |
| ROL-10 | MOD-06 / FEA-16 | View, Create | Database | Own gig applications; non-overlapping windows | Yes | INFERRED | Docket p.2 (Sec 2), p.8 (B35); P1 F2.5 | One-way bidding; overlap rejected by DB (GAP-03). |

### 4.3 Restrictions, Blocking and Escalations (G3)

| ID | Restricted actor / role | Prohibited action | Guard / blocking condition | Violation outcome | Escalation / audit owner | Status | Source | Note |
|---|---|---|---|---|---|---|---|---|
| RST-01 | ROL-07 | View or act on job requirements not assigned to their own company | Effective-dated recruiter-to-company mapping enforced in DB or access layer | Zero rows returned / access denied | NOT STATED | STATED | Docket p.2 (Sec 3), p.8 (B34); P1 BR-08 | Owner not stated (GAP-12). |
| RST-02 | ROL-08 | View, request sourcing for, or work on job requirements not open to consultants | `consultant_open` flag check enforced in DB or access layer | Action rejected / access denied | NOT STATED | STATED | Docket p.2 (Sec 3), p.9 (B46); P1 BR-09 | Owner not stated (GAP-12). |
| RST-03 | ROL-06, ROL-07, ROL-08 | View a candidate who has blocked that employer, recruiter, or consultant | Blocking list lookup excluding blocked party from candidate visibility | Zero rows returned / candidate hidden | NOT STATED | CONFLICTING | Docket p.2 (Sec 2, 3), p.3 (Sec 4 Tier 2), p.10 (B59); P1 BR-10 | Mandatory core workflow/rule on p.2 vs Tier 2 expected domain on p.3 (GAP-01). Owner not stated (GAP-12). |
| RST-04 | ROL-07 | Register candidates on a candidate's behalf (proxy registration) | Candidate registration blocked for recruiter role; contact only | Action rejected | NOT STATED | STATED | Docket p.2 (Sec 3); P1 BR-11 | Owner not stated (GAP-12). |
| RST-05 | ROL-01, ROL-02, ROL-03, ROL-04, ROL-05, ROL-06, ROL-07, ROL-08, ROL-09, ROL-10 | Update or delete audit trail records | Append-only privilege enforcement (zero UPDATE/DELETE privileges for application users) | Database rejects update or delete | NOT STATED | STATED | Docket p.2 (Sec 3), p.4 (Sec 5 RG4); P1 BR-12 | Owner not stated (GAP-12). |
| RST-06 | ROL-03, ROL-06, ROL-07 | Hold more active sessions than allowed by licence `max_devices_per_user` | Login-time active session count check excluding expired/revoked sessions via DB constraint or transactional locking | Login blocked and attempt recorded in audit trail | NOT STATED | STATED | Docket p.4 (Sec 5 RG2, RG9), p.9 (B45); P1 BR-14, BR-15 | Numeric limits per plan NOT STATED (GAP-09). Owner not stated (GAP-12). |
| RST-07 | ROL-01, ROL-02, ROL-03, ROL-04, ROL-05, ROL-06, ROL-07, ROL-08, ROL-09, ROL-10 | Update or delete payment or wallet ledger entries | Append-only ledger rule; corrections must be new entries referencing original | Database rejects update or delete | NOT STATED | STATED | Docket p.4 (Sec 5 RG10); P1 BR-16 | Owner not stated (GAP-12). |
| RST-08 | ROL-01, ROL-02, ROL-03, ROL-04, ROL-05, ROL-06, ROL-07, ROL-08, ROL-09, ROL-10 | Update or delete profile download history or profile view history records | Append-only history rule | Database rejects update or delete | NOT STATED | STATED | Docket p.4 (Sec 5 RG10); P1 BR-18 | Owner not stated (GAP-12). |
| RST-09 | ROL-06 | Define or assign separate sub-roles inside an employer organisation (e.g. posting, interviewing, pipeline) in this version | Explicit v1 scope exclusion; single Employer role only | Excluded from v1 design (extension plan required) | NOT STATED | STATED | Docket p.2 (Sec 3); P1 BR-21, BR-48 | Owner not stated (GAP-12). |
| RST-10 | ROL-10 | Hold overlapping gig assignment windows for the same gig worker | Database constraint/check preventing overlapping assignment windows per worker | Overlapping gig assignment rejected | NOT STATED | STATED | Docket p.8 (Phase 2 B35); P1 BR-06 | Owner not stated (GAP-12). |
| RST-11 | ROL-06, ROL-10 | Submit two-way bids on gig requests | One-way bidding rule (gig workers apply; requester accepts or rejects) | Reverse bids disallowed | NOT STATED | STATED | Docket p.2 (Sec 2); P1 BR-02 | Owner not stated (GAP-12). |

---

## 5. Links

| Actor | Stakeholder | Roles held | Edge profile | Restrictions applying |
|---|---|---|---|---|
| ACT-01 | STK-07 | ROL-01 | NONE | RST-05, RST-07, RST-08 |
| ACT-02 | STK-07 | ROL-02 | NONE | RST-05, RST-07, RST-08 |
| ACT-03 | STK-07 | ROL-03 | NONE | RST-05, RST-06, RST-07, RST-08 |
| ACT-04 | NONE | ROL-04 | NONE | RST-05, RST-07, RST-08 |
| ACT-05 | STK-02 | ROL-05 | NONE | RST-05, RST-07, RST-08 |
| ACT-06 | STK-03 | ROL-06 | NONE | RST-03, RST-05, RST-06, RST-07, RST-08, RST-09, RST-11 |
| ACT-07 | STK-04 | ROL-07 | NONE | RST-01, RST-03, RST-04, RST-05, RST-06, RST-07, RST-08 |
| ACT-08 | STK-05 | ROL-08 | NONE | RST-02, RST-03, RST-05, RST-07, RST-08 |
| ACT-09 | STK-06 | ROL-09 | NONE | RST-05, RST-07, RST-08 |
| ACT-10 | NONE | NONE | EDG-01 | NONE |
| ACT-11 | NONE | NONE | EDG-02 | NONE |
| ACT-12 | NONE | NONE | EDG-03 | NONE |
| ACT-13 | NONE | NONE | EDG-04 | NONE |
| ACT-14 | NONE | NONE | EDG-05 | NONE |
| ACT-15 | NONE | NONE | EDG-06 | NONE |
| ACT-16 | NONE | NONE | EDG-07 | NONE |
| ACT-17 | NONE | NONE | EDG-08 | NONE |
| ACT-18 | NONE | NONE | EDG-09 | NONE |
| ACT-19 | NONE | NONE | EDG-10 | NONE |
| ACT-20 | STK-08 | ROL-10 | NONE | RST-05, RST-07, RST-08, RST-10, RST-11 |

---

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
|---|---|---|---|---|---|
| GAP-01 | CONFLICTING — Blocking lists priority (mandatory core workflow/rule on p.2 vs Tier 2 expected domain on p.3) | RST-03 | Are blocking lists mandatory (Tier 1/core rule) or optional with justification (Tier 2)? | NOT STATED | NOT STATED |
| GAP-02 | NOT STATED — Gig worker omitted from Section 1 stakeholders and Section 3 actors | STK-08, ACT-20, ROL-10 | Should Gig worker be formally listed as a stakeholder in Section 1 and an actor in Section 3 alongside Candidate? | NOT STATED | NOT STATED |
| GAP-03 | INFERRED — Formal RBAC role for Gig worker distinct from Candidate | ROL-10, ACT-20 | Should Gig worker have a formal separate RBAC role distinct from Candidate (ROL-05)? | NOT STATED | NOT STATED |
| GAP-04 | NOT STATED — Primary goals, duties, and exact permissions for Super Admin, Admin, Account Admin, Guest, and Placement Officer (TPO) | ACT-01..04, ACT-09, ROL-01..04, ROL-09, G2 | What are the specific goals, duties, and View/Create/Edit/Approve/Delete permissions for each of these five roles? | NOT STATED | NOT STATED |
| GAP-05 | NOT STATED — Stakeholder Influence ratings and review/communication needs | STK-01..08 | What Influence level (High/Medium/Low) and review/communication cadence applies to each stakeholder? | NOT STATED | NOT STATED |
| GAP-06 | NOT STATED — Actor frequency of use and detailed pain points/constraints | ACT-01..20 | What is the expected frequency of use and operational pain point for each actor/persona? | NOT STATED | NOT STATED |
| GAP-07 | NOT STATED — Role hierarchy / inheritance between Super Admin, Admin, Account Admin, and Employer | ROL-01..03, ROL-06 | Does Super Admin inherit Admin, or Account Admin inherit Employer, or are all roles flat and independent? | NOT STATED | NOT STATED |
| GAP-08 | NOT STATED — Access scope boundary for Placement Officer (TPO) | ROL-09 | Is a Placement Officer scoped to a single campus/organisation, Whole system, or another tenant unit? | NOT STATED | NOT STATED |
| GAP-09 | NOT STATED — Numeric licence user and device limits per plan and which roles require licences | ROL-01..10 | What numeric `max_users` and `max_devices_per_user` apply per plan, and which roles count against a licence? | NOT STATED | NOT STATED |
| GAP-10 | NOT STATED — Authentication methods beyond password hashing (OTP, SSO, MFA) and session timeout/release rules | ROL-01..10 | Which authentication methods are required, and what inactivity timeout releases an active session? | NOT STATED | NOT STATED |
| GAP-11 | NOT STATED — External boundary ownership, failure/outage impact, idempotency, and audit rules | EDG-01..09, ACT-10..18 | For each external system, which party is source of truth, and what are the failure/outage, idempotency, and audit rules? | NOT STATED | NOT STATED |
| GAP-12 | NOT STATED — Escalation / audit owner for every restriction and violation rule | RST-01..11 | Which role or team owns audit review and escalation when each restriction rule is violated? | NOT STATED | NOT STATED |
| GAP-13 | NOT STATED — Dedicated Auditor, Support, or Regulator edge actor profiles | Section 3.3 (P3) | Are separate Auditor, Support agent, or Regulator actors needed outside the nine named Section 3 actors? | NOT STATED | NOT STATED |
| GAP-14 | NOT STATED — Source docket version number and publication date | Section 1 (Document details) | What is the official version number and publication date of Talentra-Database-Design-Hackathon-Docket.pdf? | NOT STATED | NOT STATED |
| GAP-15 | NOT STATED — Exact enforcement layer (`Database` vs `Access layer`) for each permission row | Section 4.2 (G2) | Which specific permissions must be enforced in PostgreSQL/MySQL directly versus in the application access layer? | NOT STATED | NOT STATED |
| GAP-16 | NOT STATED — Maximum message body length retained for notification delivery audit | EDG-06, ACT-15 | What maximum notification message body length (characters/bytes) may be stored for audit purposes? | NOT STATED | NOT STATED |

---

## 7. Text left out

| Source | What it covers | Why it was left out |
|---|---|---|
| Docket p.1 (Cover) | Hackathon duration (2 days), team size (3 to 5), confidentiality notice, DB engine choice (PostgreSQL or MySQL) | Hackathon administration and technology choice, not a stakeholder, actor, role, or access-governance item. |
| Docket p.3 (Sec 4) | Competitive coverage benchmark instructions (Naukri, Monster, LinkedIn) | Evaluation task, not an actor, persona, or permission requirement. |
| Docket p.4 (Sec 5 RG1, RG3, RG5, RG7, RG8) | SQL naming conventions, standard column domains, nullability documentation, UTF-8/translation rules, physical object naming | Physical database design standards outside Phase 2 actor/role/governance scope (except audit, licence/session, and append-only rules captured in G1–G3). |
| Docket p.5 (Sec 6) | Recommended laptop hardware specification, laptop/full-scale row counts, extrapolation model, synthetic data generator | Environment sizing and performance validation deliverables, not actor/persona/role definitions. |
| Docket p.6–11 (Sec 7) | Module list, ownership tables, and milestone task checklists (B1–B82) except rules on effective-dated recruiter mapping (B34), non-overlapping gig windows (B35), device limit concurrency (B45), consultant openness (B46), blocking visibility (B59), and password hashing (B78) | Delivery schedule and project management plan; unrelated Phase 1 module/owner conflicts remain tracked in Phase 1 output (`5 Requirement Analysis Docket - Talentra v1.2.docx`). |
| Docket p.12 | "Good luck" closing message | Non-requirement closing text. |

---

## 8. Words and short forms

| Term | Meaning in this project |
|---|---|
| OSG | Output Schema Graph, the structured template used to define Phase 2 stakeholders, actors, personas, roles, permissions, and restrictions. |
| RBAC | Role-based access control; referenced in role/access-control enforcement and inferred role definitions. |
| TPO | Placement Officer (Training and Placement Officer) actor (`ACT-09`, `ROL-09`). |
| RG | Rule group in Section 5 of the Talentra Hackathon Docket (Data Standards and Domain Rules). |
| append-only | Record storage rule permitting inserts only, prohibiting updates or deletes by application users (audit trail, payment/wallet ledgers, download/view history). |
| effective-dated | Record tracking validity across time via start/end dates, required for recruiter-to-organisation mapping (Docket p.8 B34). |
| one-way bidding | Gig marketplace rule where gig workers apply to gig requests and requesters accept or reject; bids do not flow in both directions (Docket p.2 Sec 2). |
| idempotency | Property ensuring duplicate external events are prevented; required participant decision for each integration boundary (Docket p.5 Sec 6). |
| OTP / SSO / MFA | One-time password, Single Sign-On, and Multi-Factor Authentication sign-in methods noted as `NOT STATED` in GAP-10. |
| Tier 1 / Tier 2 / Tier 3 | Data domain priority tiers in Docket Section 4: Mandatory (Tier 1), Expected (Tier 2), Optional (Tier 3). |
| MOD-xx / FEA-xx | Module and Feature identifiers carried forward from the approved Phase 1 Requirement Analysis Docket (`v1.2`). |
| BR-xx | Business rule identifiers carried forward from the approved Phase 1 Requirement Analysis Docket (`v1.2`). |
| P1 | Reference to approved upstream Phase 1 output (`5 Requirement Analysis Docket - Talentra v1.2.docx`). |

---

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
|---|---|---|---|---|---|
| 1.0 | 2026-12-31 | First version | 59 core items added (44 STATED, 14 INFERRED, 1 CONFLICTING): 8 STK, 20 ACT (10 Person, 9 External, 1 Job), 10 EDG, 10 ROL, 11 RST; 53 G2 Role-Permission rows; 16 GAP rows | Initial isolated Phase 2 OSG fill (`phase2_trial_1`) from Talentra Hackathon Docket PDF and Phase 1 v1.2 output | Gemini Helium (Medium), phase2_trial_1 |