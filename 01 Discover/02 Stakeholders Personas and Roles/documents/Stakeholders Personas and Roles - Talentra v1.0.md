# Stakeholders, Personas and Roles: Output Schema Graph (OSG)

Version 1.0 (PROVISIONAL) · Date: 2026-12-31

---

## 1. Document details

| Detail | Value |
| --- | --- |
| Project | Talentra |
| Phase | Stage 1 (Discover) · Phase 2 (Stakeholders, Personas and Roles) |
| Source documents | Talentra-Database-Design-Hackathon-Docket.pdf (version NOT STATED, date NOT STATED); 5 Requirement Analysis Docket - Talentra v1.2.docx (version 1.2 PROVISIONAL, date 2026-12-31) |
| OSG version used | Version 1.0 · Date: 2026-12-31 |
| Prepared by | Gemini Helium (Medium), phase2_final_v1.0 |
| Reviewed by | NOT REVIEWED |
| Document version | 1.0 (PROVISIONAL) |

---

## 2. Stakeholders, Personas and Roles in numbers

Talentra serves candidates, gig workers, employers, recruiters, consultants, placement officers (TPOs), and administrators (Super Admin, Admin, Account Admin), plus unauthenticated Guests, supported by nine external integration systems and one inferred data-retention scheduler. Access boundaries require database- or access-layer RBAC enforcement, effective-dated recruiter-to-company scoping, consultant-openness scoping, candidate-initiated blocking, one-way gig bidding, append-only audit/ledger/history records, and licence-based device/session limits, with employer sub-roles explicitly excluded for this version. The biggest open gaps are unstated exact permissions and goals for Super Admin, Admin, Account Admin, Guest, and TPO, missing stakeholder influence/communication/frequency values, missing external-boundary outage/idempotency/ownership rules, missing escalation owners for all 15 restriction rules, and the omitted Gig worker stakeholder/actor entry in Docket Sections 1 and 3.

| ID | Count | Number |
| --- | --- | --- |
| Q1 | Stakeholders (STK) | 8 |
| Q2 | Person Actors (ACT Person) | 10 |
| Q3 | External System Actors (ACT External) | 9 |
| Q4 | Scheduled Job Actors (ACT Job) | 1 |
| Q5 | Total Actors (Q2 + Q3 + Q4) | 20 |
| Q6 | Edge & System Actor Profiles (EDG) | 10 |
| Q7 | Roles (ROL) | 10 |
| Q8 | Role-Permission rows (G2) | 53 |
| Q9 | Restrictions & Escalation rules (RST) | 15 |
| Q10 | Total core items (Q1 + Q5 + Q6 + Q7 + Q9) | 63 |
| Q11 | Core items STATED | 48 |
| Q12 | Core items INFERRED | 14 |
| Q13 | Core items CONFLICTING | 1 |
| Q14 | Open gaps (GAP) | 20 |

---

## 3. Group A: People, Systems and Personas

### 3.1 Stakeholders (P1)

| ID | Stakeholder | Type | Interest / concern | Influence | Key expectations | Review / comm. need | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| STK-01 | Northbridge Workforce Systems | Internal | Operating company and hackathon sponsor; legacy systems hold job requirements, candidate profiles, and applications in inconsistent formats; low candidate retention; no single view of hiring pipeline; gig/project-based work is primary revenue category. | NOT STATED | Consolidate legacy systems, deliver single pipeline view, improve retention, support transactional workflows and analytics at 10M profiles / 1M jobs / 100M applications, and exceed competitor coverage (Naukri, Monster, LinkedIn). | NOT STATED | STATED | Docket p.1 (Cover), p.2 (Sec 1, 2), p.3 (Sec 4); Phase 1 STK-01, BRQ-01..06 | Influence rating and review/comm. need not stated in source (GAP-02, GAP-03). |
| STK-02 | Candidates | End user | Seeking permanent or temporary jobs; profile/resume building, self-assessment, job search, application tracking, and privacy control. | NOT STATED | Register, log in, manage profile/resume, take self-assessments, search/apply for jobs, track status, receive job alerts, and block employers, recruiters, or consultants. | NOT STATED | STATED | Docket p.2 (Sec 1, 2, 3); Phase 1 STK-02 | Permanent and temporary candidates only; gig workers tracked separately in STK-08. Influence and review/comm. need not stated (GAP-02, GAP-03). |
| STK-03 | Employers | End user | External client organisations posting job requirements and gig requests; also act as gig requesters. | NOT STATED | Register and verify organisation, post jobs/questionnaires/gig requests, manage applications and consultant requests, recharge wallet, maintain gig worker lists/blacklists, and rate completed gigs. | NOT STATED | STATED | Docket p.2 (Sec 1, 2, 3); Phase 1 STK-03 | Classified as End user (external client/requester organisation). Influence and review/comm. need not stated (GAP-02, GAP-03). |
| STK-04 | Recruiters | End user | Staffing/company recruiters sourcing candidates for assigned company job requirements. | NOT STATED | View and act on job requirements assigned to own company, source candidates, execute bulk outreach, and download profiles under credit deduction. | NOT STATED | STATED | Docket p.2 (Sec 1, 2, 3); Phase 1 STK-04 | Restricted to assigned company; cannot register candidates on their behalf. Influence and review/comm. need not stated (GAP-02, GAP-03). |
| STK-05 | Consultants | End user | Freelance recruiters operating in the consultant marketplace. | NOT STATED | Request to source and work on job requirements marked open to consultants. | NOT STATED | STATED | Docket p.2 (Sec 1, 2, 3); Phase 1 STK-05 | Scoped to consultant-open requirements only. Influence and review/comm. need not stated (GAP-02, GAP-03). |
| STK-06 | Placement officers | End user | Campus/TPO placement stakeholders in platform scope (specific expectations beyond campus/fresher hiring context NOT STATED). | NOT STATED | NOT STATED | NOT STATED | STATED | Docket p.2 (Sec 1, 2, 3); Phase 1 STK-06 | Specific concerns and expectations not detailed in source (GAP-02, GAP-03, GAP-06). |
| STK-07 | Administrators | Internal | Platform and account administrators (Super Admin, Admin, Account Admin). | NOT STATED | Enforce role-based access, manage accounts/licences/sessions, and monitor append-only audit trails (exact separation of duties NOT STATED). | NOT STATED | STATED | Docket p.2 (Sec 1, 3), p.3 (Sec 4); Phase 1 STK-07 | Covers both platform admins and account admins. Influence and review/comm. need not stated (GAP-02, GAP-03). |
| STK-08 | Gig workers | End user | Independent workers participating in short-duration, project-based gig work. | NOT STATED | Maintain a separate gig worker profile with availability, service offerings, and charge rates; apply to gig requests (one-way). | NOT STATED | INFERRED | Docket p.2 (Sec 2), p.3 (Sec 4); Phase 1 STK-08 | Inferred because Docket Sec 2 specifies a distinct gig worker profile, though omitted from Sec 1 stakeholder list (GAP-04). Influence and review/comm. need not stated (GAP-02, GAP-03). |

### 3.2 Actors and Personas (P2)

| ID | Actor / Persona | Actor type | Roles held | Primary goal | Frequency of use | Core tasks / touchpoints | Pain points & constraints | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACT-01 | Super Admin | Person | ROL-01 | NOT STATED | NOT STATED | NOT STATED | Privileges must be enforced in DB/access layer; sensitive actions audited (append-only). Specific pain points NOT STATED. | STATED | Docket p.2 (Sec 3); Phase 1 ACT-01, ROL-01 | Exact goals, tasks, and responsibilities not detailed in source (GAP-05, GAP-06). |
| ACT-02 | Admin | Person | ROL-02 | NOT STATED | NOT STATED | NOT STATED | Privileges must be enforced in DB/access layer; sensitive actions audited (append-only). Specific pain points NOT STATED. | STATED | Docket p.2 (Sec 3); Phase 1 ACT-02, ROL-02 | Exact goals, tasks, and responsibilities not detailed in source (GAP-05, GAP-06). |
| ACT-03 | Account Admin | Person | ROL-03 | NOT STATED | NOT STATED | Referenced in Account and organisation domain (managing account administrators and organisation hierarchy). | Privileges must be enforced in DB/access layer; licence/device limits apply. Specific pain points NOT STATED. | STATED | Docket p.2 (Sec 3), p.3 (Sec 4), p.6 (Sec 7), p.8 (B25); Phase 1 ACT-03, ROL-03 | Exact goals and tasks not detailed in source (GAP-05, GAP-06). |
| ACT-04 | Guest | Person | ROL-04 | NOT STATED | NOT STATED | NOT STATED | Unauthenticated/guest access boundaries and pain points NOT STATED. | STATED | Docket p.2 (Sec 3); Phase 1 ACT-04, ROL-04 | Exact goals, permissions, and tasks not detailed in source (GAP-05, GAP-06). |
| ACT-05 | Candidate | Person | ROL-05 | Register, log in, build profile and resume, self-assess, search and apply for jobs, block parties. | NOT STATED | Registration, login, profile building, resume creation, self-assessment, job search, application, status tracking, blocking users/companies, notifications/job alerts, support tickets/FAQs. | Candidate retention on existing channels is low (legacy issue); can block employers, recruiters, or consultants; resume creation, self-assessment, job search history, blocking, and support tickets have core-workflow vs Tier 2 priority conflicts. | STATED | Docket p.2 (Sec 1, 2, 3), p.3 (Sec 4 Tier 2); Phase 1 ACT-05, ROL-05, WF-01, WF-02, WF-07, WF-10 | Permanent and temporary candidates only; gig workers have a separate entry (ACT-20). Frequency not stated (GAP-05). |
| ACT-06 | Employer | Person | ROL-06 | Register/verify organisation, post jobs/gigs, manage applications and consultant requests, recharge wallet, rate gigs. | NOT STATED | Employer/client registration & verification, job requirement posting, questionnaire creation, candidate sourcing, accept/decline consultant requests, wallet recharge & credit consumption, post gig requests, accept/reject gig applications, manage favourite/blacklisted gig workers, rate completed gigs, support tickets. | No single view of hiring pipeline in legacy systems; sub-roles inside employer organisation are explicitly out of scope for this version; blocked candidates must not be visible. | STATED | Docket p.2 (Sec 1, 2, 3), p.3 (Sec 4); Phase 1 ACT-06, ROL-06, WF-03, WF-04, WF-05, WF-06, WF-08, WF-11 | Also referred to as requester in gig workflows. Frequency not stated (GAP-05). |
| ACT-07 | Recruiter | Person | ROL-07 | View/act on assigned company job requirements, source candidates, bulk outreach, download profiles. | NOT STATED | View/act on job requirements assigned to own company, candidate sourcing & shortlisting, bulk outreach, profile downloads (credit consumption), shortlist/bookmark history. | Restricted to job requirements assigned to own company (effective-dated mapping); cannot register candidates on a candidate's behalf (contact only); cannot see candidates who blocked them. | STATED | Docket p.2 (Sec 2, 3), p.3 (Sec 4), p.8 (B34); Phase 1 ACT-07, ROL-07, WF-05, WF-07 | Company-scoped via effective-dated recruiter mapping. Frequency not stated (GAP-05). |
| ACT-08 | Consultant | Person | ROL-08 | Request to source and work on job requirements open to consultants. | NOT STATED | Submit consultant sourcing requests for jobs open to consultants; source candidates upon employer acceptance. | Restricted strictly to job requirements marked open to consultants; cannot see candidates who blocked them; freelance recruiter in consultant marketplace. | STATED | Docket p.2 (Sec 2, 3), p.3 (Sec 4), p.9 (B46); Phase 1 ACT-08, ROL-08, WF-06 | Freelance recruiter in the consultant marketplace. Frequency not stated (GAP-05). |
| ACT-09 | Placement Officer (TPO) | Person | ROL-09 | NOT STATED | NOT STATED | NOT STATED | Specific access constraints and pain points NOT STATED. | STATED | Docket p.2 (Sec 3); Phase 1 ACT-09, ROL-09 | Exact goals, tasks, and permissions not detailed in source (GAP-05, GAP-06). |
| ACT-10 | Payment gateway | External system | NOT APPLICABLE | Process payment transactions and return status/references. | NOT STATED | Wallet recharge, payment orders, payment status, refunds. | Talentra does not store card or bank data; outage/failure/idempotency rules NOT STATED (participant decision). | STATED | Docket p.5 (Sec 6); Phase 1 ACT-10, WF-08 | External integration boundary (GAP-05, GAP-11). |
| ACT-11 | Identity verification service | External system | NOT APPLICABLE | Perform national identity checks and return verification outcome/token. | NOT STATED | National identity verification checks. | Talentra does not store raw identity numbers in clear text; outage/failure/idempotency rules NOT STATED (participant decision). | STATED | Docket p.5 (Sec 6); Phase 1 ACT-11 | External integration boundary (GAP-05, GAP-11). |
| ACT-12 | Company registration and tax verification service | External system | NOT APPLICABLE | Verify employer registration and tax identifiers. | NOT STATED | Company registration and tax identifier verification lookups. | Stores verification status and lookup identifiers only; outage/failure/idempotency rules NOT STATED (participant decision). | STATED | Docket p.5 (Sec 6); Phase 1 ACT-12, WF-03 | External integration boundary (GAP-05, GAP-11). |
| ACT-13 | Gig fulfilment system | External system | NOT APPLICABLE | Execute gig fulfilment and provide reconciled status and earnings. | NOT STATED | Receive handoff reference for accepted gigs; return assignment status and estimated/total/projected earnings. | Talentra does not run fulfilment internally; outage/failure/idempotency rules NOT STATED (participant decision). | STATED | Docket p.2 (Sec 2), p.5 (Sec 6); Phase 1 ACT-13, WF-11 | External integration boundary (GAP-05, GAP-11). |
| ACT-14 | Legacy job and candidate systems | External system | NOT APPLICABLE | Provide migration and periodic sync data. | NOT STATED | Source of migration and periodic sync for job requirements, candidate profiles, and applications. | Holds data in inconsistent formats; sync direction per field and conflict rules NOT STATED (participant decision); ETL out of hackathon scope. | STATED | Docket p.2 (Sec 1), p.5 (Sec 6); Phase 1 ACT-14 | External integration boundary (GAP-05, GAP-11). |
| ACT-15 | Messaging and notification providers | External system | NOT APPLICABLE | Deliver email, SMS, and messaging app notifications. | NOT STATED | Outbound notification and job alert delivery; return delivery status. | Does not store message bodies longer than required for audit (max length NOT STATED); outage/failure/idempotency rules NOT STATED. | STATED | Docket p.2 (Sec 2), p.5 (Sec 6); Phase 1 ACT-15, WF-09 | External integration boundary (GAP-05, GAP-11, GAP-15). |
| ACT-16 | Social sharing platform | External system | NOT APPLICABLE | Receive outbound share links. | NOT STATED | Outbound sharing links; Talentra stores share events only. | Does not store external post content; outage/failure/idempotency rules NOT STATED (participant decision). | STATED | Docket p.5 (Sec 6); Phase 1 ACT-16 | External integration boundary (GAP-05, GAP-11). |
| ACT-17 | Mapping and geolocation service | External system | NOT APPLICABLE | Provide optional coordinates and place references. | NOT STATED | Geolocation lookup returning coordinates and place references. | Optional integration boundary; outage/failure/idempotency rules NOT STATED (participant decision). | STATED | Docket p.5 (Sec 6); Phase 1 ACT-17 | Optional external integration boundary (GAP-05, GAP-11). |
| ACT-18 | Company review and salary data provider | External system | NOT APPLICABLE | Provide reference company review and salary benchmark data. | NOT STATED | Reference data supply with source attribution and refresh date. | Reference only; outage/failure/idempotency rules NOT STATED (participant decision). | STATED | Docket p.5 (Sec 6); Phase 1 ACT-18 | External integration boundary (GAP-05, GAP-11). |
| ACT-19 | Data retention scheduler | Scheduled job | NOT APPLICABLE | Enforce candidate data retention, inactivity cleanup, and deletion-on-request rules. | NOT STATED | Scheduled retention evaluation and archival/deletion processing per entity. | Numeric retention durations (months/years) NOT STATED; may be implemented in schema or scheduled process. | INFERRED | Docket p.4 (Sec 5 RG4); Phase 1 ACT-19, NFR-CMP-04 | Inferred from RG4 ("in the schema or in a scheduled process") (GAP-05, GAP-12). |
| ACT-20 | Gig worker | Person | ROL-10 | Maintain separate gig worker profile, availability, service offerings, and charge rates; apply to gig requests (one-way). | NOT STATED | Manage gig worker profile, availability, service offerings, charge rates, and gig projects; apply to gig requests. | Separate profile from permanent/temporary candidates; one-way bidding only; no overlapping gig assignment windows; fulfilment and earnings handled externally. | INFERRED | Docket p.2 (Sec 2), p.3 (Sec 4), p.8 (B35); Phase 1 ACT-20, ROL-10, WF-11 | Omitted from Docket Sec 3 actors list; linked to inferred ROL-10 (GAP-04, GAP-05). |

### 3.3 Edge and System Actors (P3)

| ID | Actor / System | Category | Trigger / interaction event | Data exchanged / read | Failure / outage impact | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EDG-01 | Payment gateway | External provider | Employer initiates wallet recharge, subscription payment, or refund | Outbound: payment order/refund request; Inbound: transaction references, status, amounts (no card or bank data stored) | NOT STATED | STATED | Docket p.5 (Sec 6); Phase 1 ACT-10, ENT-36 | Failure/outage behaviour, ownership, idempotency, and audit are participant decisions (GAP-11). |
| EDG-02 | Identity verification service | External provider | National identity verification check triggered | Inbound: verification outcome and token (no raw identity numbers in clear text) | NOT STATED | STATED | Docket p.5 (Sec 6); Phase 1 ACT-11 | Failure/outage behaviour, ownership, idempotency, and audit are participant decisions (GAP-11). |
| EDG-03 | Company registration and tax verification service | External provider | Employer/client organisation registration and verification | Outbound: lookup identifiers; Inbound: verification status | NOT STATED | STATED | Docket p.5 (Sec 6); Phase 1 ACT-12, WF-03 | Failure/outage behaviour, ownership, idempotency, and audit are participant decisions (GAP-11). |
| EDG-04 | Gig fulfilment system | External provider | Gig application accepted (handoff) and status/earnings reconciliation | Handoff reference, assignment status, reconciled earnings (estimated, total, projected) | NOT STATED | STATED | Docket p.2 (Sec 2), p.5 (Sec 6); Phase 1 ACT-13, ENT-24, ENT-27, WF-11 | Does not run fulfilment internally; failure/outage behaviour is participant decision (GAP-11). |
| EDG-05 | Legacy job and candidate systems | External provider | Migration and periodic sync | Job requirements, candidate profiles, and applications (sync direction per field and conflict rule participant decisions) | NOT STATED | STATED | Docket p.2 (Sec 1), p.5 (Sec 6); Phase 1 ACT-14 | ETL and migration are out of hackathon scope; failure/outage behaviour is participant decision (GAP-11). |
| EDG-06 | Messaging and notification providers | External provider | Notification or job alert dispatch event | Outbound: email, SMS, messaging app dispatch; Inbound: delivery status (no message bodies longer than required for audit) | NOT STATED | STATED | Docket p.2 (Sec 2), p.5 (Sec 6); Phase 1 ACT-15, WF-09 | Max audit body length and failure/outage behaviour NOT STATED (GAP-11, GAP-15). |
| EDG-07 | Social sharing platform | External provider | User initiates outbound social share | Outbound links only; share event metadata stored (no external post content) | NOT STATED | STATED | Docket p.5 (Sec 6); Phase 1 ACT-16, ENT-48 | Failure/outage behaviour is participant decision (GAP-11). |
| EDG-08 | Mapping and geolocation service | External provider | Optional location coordinate/place lookup | Coordinates (latitude/longitude) and place references | NOT STATED | STATED | Docket p.5 (Sec 6); Phase 1 ACT-17 | Optional boundary; failure/outage behaviour is participant decision (GAP-11). |
| EDG-09 | Company review and salary data provider | External provider | Reference data refresh | Company review and salary benchmark reference data with source attribution and refresh date | NOT STATED | STATED | Docket p.5 (Sec 6); Phase 1 ACT-18 | Reference only; failure/outage behaviour is participant decision (GAP-11). |
| EDG-10 | Data retention scheduler | Scheduled job | Scheduled retention check, inactivity threshold reached, or deletion request | Reads candidate data entities and lifecycle/retention metadata; performs deletion or archival | NOT STATED | INFERRED | Docket p.4 (Sec 5 RG4); Phase 1 ACT-19, NFR-CMP-04 | Inferred from RG4 ("in the schema or in a scheduled process"); numeric retention duration and failure impact NOT STATED (GAP-12). |

---

## 4. Group B: Roles, Permissions and Governance

### 4.1 Roles and Hierarchy (G1)

| ID | Role | Scope | Parent / inherits | Sub-role exclusion note | Auth / session constraint | Licence / device limit rule | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ROL-01 | Super Admin | Whole system | None | NOT APPLICABLE | Password hashing (B78); sessions tracked with device_id, started_at, last_activity_at, ended_at; MFA/SSO/OTP NOT STATED | Active sessions <= licence `max_devices_per_user`; expired/revoked excluded; attempt to exceed audited | INFERRED | Docket p.2 (Sec 3), p.4 (Sec 5 RG9), p.11 (B78); Phase 1 ROL-01 | Actor listed in Sec 3; RBAC role inferred. Whole-system scope inferred from name; exact permissions and inheritance NOT STATED (GAP-07, GAP-08, GAP-09). |
| ROL-02 | Admin | Whole system | None | NOT APPLICABLE | Password hashing (B78); sessions tracked with device_id, started_at, last_activity_at, ended_at; MFA/SSO/OTP NOT STATED | Active sessions <= licence `max_devices_per_user`; expired/revoked excluded; attempt to exceed audited | INFERRED | Docket p.2 (Sec 3), p.4 (Sec 5 RG9), p.11 (B78); Phase 1 ROL-02 | Actor listed in Sec 3; RBAC role inferred. Exact scope vs Super Admin and inheritance NOT STATED (GAP-07, GAP-08, GAP-09). |
| ROL-03 | Account Admin | Organisation | None | NOT APPLICABLE | Password hashing (B78); sessions tracked with device_id, started_at, last_activity_at, ended_at; MFA/SSO/OTP NOT STATED | Active sessions <= licence `max_devices_per_user`; expired/revoked excluded; attempt to exceed audited | INFERRED | Docket p.2 (Sec 3), p.3 (Sec 4), p.4 (Sec 5 RG9), p.6 (Sec 7), p.11 (B78); Phase 1 ROL-03 | Actor listed in Sec 3; RBAC role inferred. Linked to Account and organisation domain; exact privileges NOT STATED (GAP-07, GAP-08, GAP-09). |
| ROL-04 | Guest | Self-only | None | NOT APPLICABLE | NOT STATED | NOT APPLICABLE | INFERRED | Docket p.2 (Sec 3); Phase 1 ROL-04 | Actor listed in Sec 3; RBAC role inferred. Exact unauthenticated scope and session rules NOT STATED (GAP-07, GAP-09, GAP-10). |
| ROL-05 | Candidate | Self-only | None | NOT APPLICABLE | Password hashing (B78); sessions tracked with device_id, started_at, last_activity_at, ended_at; MFA/SSO/OTP NOT STATED | NOT STATED | INFERRED | Docket p.2 (Sec 2, 3), p.4 (Sec 5 RG9), p.11 (B78); Phase 1 ROL-05 | Actor listed in Sec 3; RBAC role inferred. Licence/device limit applicability to candidates NOT STATED (GAP-09, GAP-10). |
| ROL-06 | Employer | Organisation | None | Separate sub-roles inside an employer organisation (e.g. posting, interviewing, pipeline) are explicitly out of scope for this version; design must explain how to extend later (BR-21, BR-48). | Password hashing (B78); sessions tracked with device_id, started_at, last_activity_at, ended_at; MFA/SSO/OTP NOT STATED | Active sessions <= licence `max_devices_per_user`; expired/revoked excluded; attempt to exceed audited | INFERRED | Docket p.2 (Sec 2, 3), p.4 (Sec 5 RG9), p.11 (B78); Phase 1 ROL-06, BR-21, BR-48 | Actor listed in Sec 3; RBAC role inferred. Also acts as requester in gig workflows (GAP-09, GAP-20). |
| ROL-07 | Recruiter | Organisation | None | NOT APPLICABLE | Password hashing (B78); sessions tracked with device_id, started_at, last_activity_at, ended_at; MFA/SSO/OTP NOT STATED | Active sessions <= licence `max_devices_per_user`; expired/revoked excluded; attempt to exceed audited | INFERRED | Docket p.2 (Sec 2, 3), p.4 (Sec 5 RG9), p.8 (B34), p.11 (B78); Phase 1 ROL-07 | Actor listed in Sec 3; RBAC role inferred. Scoped to assigned company via effective-dated mapping (GAP-09). |
| ROL-08 | Consultant | Consultant-open | None | NOT APPLICABLE | Password hashing (B78); sessions tracked with device_id, started_at, last_activity_at, ended_at; MFA/SSO/OTP NOT STATED | NOT STATED | INFERRED | Docket p.2 (Sec 2, 3), p.4 (Sec 5 RG9), p.9 (B46), p.11 (B78); Phase 1 ROL-08 | Actor listed in Sec 3; RBAC role inferred. Scoped to job requirements open to consultants. Licence applicability NOT STATED (GAP-09, GAP-10). |
| ROL-09 | Placement Officer (TPO) | Organisation | None | NOT APPLICABLE | Password hashing (B78); sessions tracked with device_id, started_at, last_activity_at, ended_at; MFA/SSO/OTP NOT STATED | NOT STATED | INFERRED | Docket p.2 (Sec 3), p.4 (Sec 5 RG9), p.11 (B78); Phase 1 ROL-09 | Actor listed in Sec 3; RBAC role inferred. Exact scope (campus/organisation), permissions, and licence applicability NOT STATED (GAP-06, GAP-07, GAP-10). |
| ROL-10 | Gig worker | Self-only | None | NOT APPLICABLE | Password hashing (B78); sessions tracked with device_id, started_at, last_activity_at, ended_at; MFA/SSO/OTP NOT STATED | NOT STATED | INFERRED | Docket p.2 (Sec 2), p.3 (Sec 4), p.4 (Sec 5 RG9), p.11 (B78); Phase 1 ROL-10 | Omitted from Docket Sec 3 actors list; role inferred from separate gig worker profile requirement (GAP-04, GAP-10). |

### 4.2 Role-Permission Matrix (G2)

| Role | Module / Feature | Permission | Enforcement layer | Data / row scoping rule | Audit required | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ROL-01 | MOD-01 / FEA-01 | View, Create, Edit, Delete | Access layer | Whole system | Yes | INFERRED | Docket p.2 (Sec 3); Phase 1 Permissions (F2.5) | Exact matrix NOT STATED; DB or access layer per Sec 3 (GAP-07, GAP-18). |
| ROL-01 | MOD-01 / FEA-02 | View, Create, Edit, Delete | Access layer | Whole system | Yes | INFERRED | Docket p.2 (Sec 3); Phase 1 Permissions (F2.5) | Exact matrix NOT STATED; DB or access layer per Sec 3 (GAP-07, GAP-18). |
| ROL-01 | MOD-04 / FEA-10 | View, Create, Edit, Approve, Delete | Access layer | Whole system | Yes | INFERRED | Docket p.2 (Sec 3); Phase 1 Permissions (F2.5) | Exact matrix NOT STATED; sensitive identity/RBAC action audited (GAP-07, GAP-18). |
| ROL-01 | MOD-04 / FEA-11 | View | Database | Whole system (append-only; no UPDATE/DELETE) | No | INFERRED | Docket p.2 (Sec 3), p.4 (Sec 5 RG4); Phase 1 Permissions (F2.5) | Read-only audit trail view; append-only enforced at DB layer. |
| ROL-01 | MOD-07 / FEA-19 | View, Create, Edit, Approve | Database | Whole system (positive-integer limits enforced) | Yes | INFERRED | Docket p.2 (Sec 3), p.4 (Sec 5 RG9); Phase 1 Permissions (F2.5) | Exact matrix NOT STATED (GAP-07, GAP-18). |
| ROL-01 | MOD-11 / FEA-29 | View | Access layer | Whole system | No | INFERRED | Docket p.2 (Sec 3), p.6 (Sec 7); Phase 1 Permissions (F2.5) | Exact matrix NOT STATED; KPIs await missing Sec 8 (GAP-07, GAP-16). |
| ROL-02 | MOD-04 / FEA-10 | View, Edit, Approve | Access layer | Whole system | Yes | INFERRED | Docket p.2 (Sec 3); Phase 1 Permissions (F2.5) | Exact matrix NOT STATED (GAP-07, GAP-18). |
| ROL-02 | MOD-04 / FEA-11 | View | Database | Whole system (append-only; no UPDATE/DELETE) | No | INFERRED | Docket p.2 (Sec 3), p.4 (Sec 5 RG4); Phase 1 Permissions (F2.5) | Read-only audit trail view; exact matrix NOT STATED (GAP-07). |
| ROL-02 | MOD-05 / FEA-13 | View, Approve | Access layer | Whole system (organisation verification) | Yes | INFERRED | Docket p.2 (Sec 3), p.3 (Sec 4); Phase 1 Permissions (F2.5) | Exact matrix NOT STATED (GAP-07, GAP-18). |
| ROL-02 | MOD-10 / FEA-28 | View, Create, Edit | Access layer | Whole system | No | INFERRED | Docket p.2 (Sec 2, 3); Phase 1 Permissions (F2.5) | Exact matrix NOT STATED; support tickets/FAQs Tier 2 conflict (GAP-07). |
| ROL-03 | MOD-05 / FEA-13 | View, Edit | Access layer | Own account / organisation hierarchy | Yes | INFERRED | Docket p.2 (Sec 3), p.3 (Sec 4); Phase 1 Permissions (F2.5) | Exact matrix NOT STATED (GAP-07, GAP-18). |
| ROL-03 | MOD-07 / FEA-19 | View, Edit | Database | Own account licence only | Yes | INFERRED | Docket p.3 (Sec 4), p.4 (Sec 5 RG9); Phase 1 Permissions (F2.5) | Exact matrix NOT STATED (GAP-07, GAP-18). |
| ROL-03 | MOD-07 / FEA-20 | View, Delete | Database | Own account users' devices/sessions (revocation) | Yes | INFERRED | Docket p.4 (Sec 5 RG9); Phase 1 Permissions (F2.5) | Revoking a device or session is an auditable action (RG9). |
| ROL-04 | MOD-03 / FEA-08 | View | Access layer | Published job requirements only | No | INFERRED | Docket p.2 (Sec 3); Phase 1 Permissions (F2.5) | Guest permissions NOT STATED (GAP-07). |
| ROL-04 | MOD-10 / FEA-28 | View | Access layer | Public FAQs only | No | INFERRED | Docket p.2 (Sec 2, 3); Phase 1 Permissions (F2.5) | Guest permissions NOT STATED (GAP-07). |
| ROL-05 | MOD-02 / FEA-03 | View, Create, Edit | Access layer | Own candidate profile only | Yes | STATED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | Personal data access/updates audited per RG6. |
| ROL-05 | MOD-02 / FEA-04 | View, Create, Edit, Delete | Access layer | Own resume versions only | No | INFERRED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | Delete permission inferred; core workflow vs Tier 2 conflict. |
| ROL-05 | MOD-02 / FEA-05 | View, Create | Access layer | Own self-assessments only | No | STATED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | Core workflow vs Tier 2 conflict in Phase 1 GAP-09. |
| ROL-05 | MOD-02 / FEA-06 | View, Create | Access layer | Own course enrolments, completion score, activity log, view history | No | INFERRED | Docket p.3 (Sec 4 Tier 2); Phase 1 Permissions (F2.5) | Tier 2 expected domains. |
| ROL-05 | MOD-03 / FEA-08 | View | Access layer | Published job requirements; own search/application history | No | STATED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | Core workflow vs Tier 2 conflict in Phase 1 GAP-42. |
| ROL-05 | MOD-03 / FEA-09 | View, Create | Access layer | Own job applications only | Yes | STATED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | Application submission creates candidate pipeline record. |
| ROL-05 | MOD-04 / FEA-12 | View, Create, Delete | Database | Own blocking list entries (hide self from blocked party) | Yes | CONFLICTING | Docket p.2 (Sec 2, 3), p.3 (Sec 4 Tier 2); Phase 1 Permissions (F2.5) | Mandatory rule on p.2 vs Tier 2 expected on p.3 (GAP-14). |
| ROL-05 | MOD-10 / FEA-26 | View, Edit | Access layer | Own notification, alert, language, and privacy preferences | No | STATED | Docket p.2 (Sec 2), p.3 (Sec 4); Phase 1 Permissions (F2.5) | Own preferences only. |
| ROL-05 | MOD-10 / FEA-27 | View, Create | Access layer | Own community posts, reactions, and outbound share events | No | INFERRED | Docket p.3 (Sec 4 Tier 2), p.5 (Sec 6); Phase 1 Permissions (F2.5) | Tier 2 expected domain; outbound share metadata only. |
| ROL-05 | MOD-10 / FEA-28 | View, Create | Access layer | Public FAQs; own support tickets | No | STATED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | Core workflow vs Tier 2 conflict in Phase 1 GAP-11. |
| ROL-06 | MOD-02 / FEA-06 | View, Create | Access layer | Own shortlist and bookmark history; blocked candidates excluded | No | STATED | Docket p.3 (Sec 4 Tier 2); Phase 1 Permissions (F2.5) | Shortlist and bookmark history for employers. |
| ROL-06 | MOD-03 / FEA-07 | View, Create, Edit | Access layer | Own organisation's job requirements and questionnaires | Yes | STATED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | No employer sub-roles in this version (RST-13). |
| ROL-06 | MOD-03 / FEA-09 | View, Edit, Approve | Access layer | Applications to own organisation's jobs; blocked candidates excluded | Yes | STATED | Docket p.2 (Sec 2), p.3 (Sec 4); Phase 1 Permissions (F2.5) | Pipeline status transitions across six stages. |
| ROL-06 | MOD-05 / FEA-13 | View, Create, Edit | Access layer | Own organisation profile, locations, tax/reg IDs | Yes | STATED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | Contains Sensitive tax/registration identifiers. |
| ROL-06 | MOD-06 / FEA-14 | View, Create, Edit | Access layer | Own gig requests only | Yes | STATED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | Window and pricing check constraints enforced. |
| ROL-06 | MOD-06 / FEA-16 | View, Approve | Database | Applications to own gig requests (one-way accept/reject) | Yes | STATED | Docket p.2 (Sec 2), p.8 (B35); Phase 1 Permissions (F2.5) | Non-overlapping gig assignment window enforced in DB. |
| ROL-06 | MOD-06 / FEA-17 | View, Create, Edit, Delete | Access layer | Own favourite and blacklisted gig worker lists | No | STATED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | Requester-maintained lists. |
| ROL-06 | MOD-06 / FEA-18 | View, Create | Access layer | Own gig handoff references and ratings of completed gigs | Yes | STATED | Docket p.2 (Sec 2), p.5 (Sec 6); Phase 1 Permissions (F2.5) | External fulfilment boundary. |
| ROL-06 | MOD-08 / FEA-21 | View, Approve | Access layer | Consultant sourcing requests for own jobs (accept/decline) | Yes | STATED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | Scoped to own organisation's job requirements. |
| ROL-06 | MOD-08 / FEA-22 | View, Create | Access layer | Candidate sourcing for own jobs; blocked candidates excluded | Yes | STATED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | Consumes wallet credits where applicable. |
| ROL-06 | MOD-09 / FEA-23 | View, Create, Edit | Database | Own organisation licence/subscription periods | Yes | INFERRED | Docket p.3 (Sec 4), p.4 (Sec 5 RG10); Phase 1 Permissions (F2.5) | Non-overlapping subscription periods enforced (RST-14). |
| ROL-06 | MOD-09 / FEA-24 | View, Create | Database | Own organisation wallet, payment orders, ledger (append-only) | Yes | STATED | Docket p.2 (Sec 2), p.3 (Sec 4), p.4 (Sec 5 RG10); Phase 1 Permissions (F2.5) | Append-only wallet/payment ledger (RST-09). |
| ROL-06 | MOD-09 / FEA-25 | View, Create | Database | Own profile download history (append-only) | Yes | STATED | Docket p.3 (Sec 4), p.4 (Sec 5 RG10); Phase 1 Permissions (F2.5) | Append-only download history with credit deduction (RST-10). |
| ROL-06 | MOD-10 / FEA-26 | View, Edit | Access layer | Own notification, language, and privacy preferences | No | STATED | Docket p.3 (Sec 4); Phase 1 Permissions (F2.5) | Own preferences only. |
| ROL-06 | MOD-10 / FEA-28 | View, Create | Access layer | Public FAQs; own support tickets | No | STATED | Docket p.2 (Sec 2); Phase 1 Permissions (F2.5) | Core workflow vs Tier 2 conflict in Phase 1 GAP-11. |
| ROL-07 | MOD-02 / FEA-06 | View, Create | Access layer | Own shortlist and bookmark history; blocked candidates excluded | No | STATED | Docket p.3 (Sec 4 Tier 2); Phase 1 Permissions (F2.5) | Shortlist and bookmark history for recruiters. |
| ROL-07 | MOD-03 / FEA-07 | View | Access layer | Job requirements assigned to own company (effective-dated mapping) | No | STATED | Docket p.2 (Sec 3), p.8 (B34); Phase 1 Permissions (F2.5) | Enforces RST-02 (assigned company only). |
| ROL-07 | MOD-03 / FEA-09 | View, Edit | Access layer | Applications for assigned company jobs; blocked candidates excluded | Yes | INFERRED | Docket p.2 (Sec 3); Phase 1 Permissions (F2.5) | Edit inferred; assigned company only (RST-02, RST-04). |
| ROL-07 | MOD-08 / FEA-22 | View, Create | Access layer | Assigned company jobs; blocked candidates excluded; contact only | Yes | STATED | Docket p.2 (Sec 2, 3); Phase 1 Permissions (F2.5) | Cannot register candidates on their behalf (RST-05). |
| ROL-07 | MOD-09 / FEA-24 | Create | Database | Own company credit consumption entries (append-only) | Yes | STATED | Docket p.2 (Sec 2), p.4 (Sec 5 RG10); Phase 1 Permissions (F2.5) | Credit consumption only; append-only ledger (RST-09). |
| ROL-07 | MOD-09 / FEA-25 | View, Create | Database | Own profile download history (append-only) | Yes | STATED | Docket p.3 (Sec 4), p.4 (Sec 5 RG10); Phase 1 Permissions (F2.5) | Append-only download history with credit deduction (RST-10). |
| ROL-08 | MOD-03 / FEA-07 | View | Database | Job requirements marked open to consultants only | No | STATED | Docket p.2 (Sec 3), p.9 (B46); Phase 1 Permissions (F2.5) | Enforces RST-03 (consultant-open only). |
| ROL-08 | MOD-08 / FEA-21 | View, Create | Database | Own sourcing requests for consultant-open jobs | Yes | STATED | Docket p.2 (Sec 2, 3), p.9 (B46); Phase 1 Permissions (F2.5) | DB rejects non-open job requests (RST-03). |
| ROL-08 | MOD-08 / FEA-22 | View, Create | Database | Consultant-open jobs; blocked candidates excluded | Yes | STATED | Docket p.2 (Sec 2, 3), p.9 (B46); Phase 1 Permissions (F2.5) | Enforces RST-03 and RST-04. |
| ROL-09 | MOD-03 / FEA-08 | View | Access layer | NOT STATED | No | INFERRED | Docket p.2 (Sec 3); Phase 1 Permissions (F2.5) | Exact TPO permissions NOT STATED (GAP-06, GAP-07). |
| ROL-09 | MOD-03 / FEA-09 | View | Access layer | NOT STATED | No | INFERRED | Docket p.2 (Sec 3); Phase 1 Permissions (F2.5) | Exact TPO permissions NOT STATED (GAP-06, GAP-07). |
| ROL-10 | MOD-06 / FEA-15 | View, Create, Edit | Access layer | Own separate gig worker profile, availability, rates, projects | Yes | INFERRED | Docket p.2 (Sec 2), p.3 (Sec 4); Phase 1 Permissions (F2.5) | Separate from candidate profile; inferred role (GAP-04, GAP-07). |
| ROL-10 | MOD-06 / FEA-16 | View, Create | Database | Own gig applications (one-way; no overlapping windows) | Yes | INFERRED | Docket p.2 (Sec 2), p.8 (B35); Phase 1 Permissions (F2.5) | One-way bidding (RST-11) and non-overlap (RST-12). |

### 4.3 Restrictions, Blocking and Escalations (G3)

| ID | Restricted actor / role | Prohibited action | Guard / blocking condition | Violation outcome | Escalation / audit owner | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RST-01 | All actors / roles (ROL-01 to ROL-10) | Enforcing privileges only in the UI | Access check occurs outside database or access layer | Privilege must be enforced in DB or access layer, not UI only | NOT STATED | STATED | Docket p.2 (Sec 3); Phase 1 BR-07, BR-49 | Escalation/audit owner not stated (GAP-13). |
| RST-02 | ACT-07 / ROL-07 (Recruiter) | Viewing or acting on job requirements not assigned to their own company | Job requirement organisation is outside recruiter's active effective-dated mapping | Access denied (zero rows returned / action rejected) | NOT STATED | STATED | Docket p.2 (Sec 3), p.8 (B34); Phase 1 BR-08 | Enforced via effective-dated recruiter mapping (GAP-13). |
| RST-03 | ACT-08 / ROL-08 (Consultant) | Working on or requesting to source for job requirements not open to consultants | Job requirement `consultant_open` flag is false / not open to consultants | Database rejects consultant action | NOT STATED | STATED | Docket p.2 (Sec 3), p.9 (B46); Phase 1 BR-09 | Database-enforced consultant openness rule (GAP-13). |
| RST-04 | ACT-06 / ROL-06 (Employer), ACT-07 / ROL-07 (Recruiter), ACT-08 / ROL-08 (Consultant) | Viewing a candidate who has blocked them | Active blocking entry exists linking candidate (blocker) and party (blocked) | Blocked party receives zero rows for that candidate | NOT STATED | CONFLICTING | Docket p.2 (Sec 2, 3), p.3 (Sec 4 Tier 2), p.10 (B59); Phase 1 BR-10, FEA-12, ENT-08 | Mandatory core rule on p.2 vs Tier 2 expected domain (omission justifiable) on p.3 (GAP-13, GAP-14). |
| RST-05 | ACT-07 / ROL-07 (Recruiter) | Registering candidates on a candidate's behalf (proxy registration) | Recruiter attempts to create/register a candidate account | Prohibited; recruiter may only contact candidates | NOT STATED | STATED | Docket p.2 (Sec 3); Phase 1 BR-11 | Contact only, no proxy registration (GAP-13). |
| RST-06 | All application users (all roles) | Updating or deleting audit trail records | Attempted UPDATE or DELETE on audit event table | Blocked; audit records are append-only | NOT STATED | STATED | Docket p.2 (Sec 3), p.4 (Sec 5 RG4); Phase 1 BR-12, FR-11 | Escalation/audit owner not stated (GAP-13). |
| RST-07 | All licensed users | Holding more active sessions than `max_devices_per_user` allowed by licence | Login attempt when active (non-expired, non-revoked) session count equals licence device limit | Login blocked and attempt recorded in audit trail | NOT STATED | STATED | Docket p.4 (Sec 5 RG9); Phase 1 BR-14, BR-15, BR-26, BR-43, FR-20 | Enforced at login via DB constraints or transactional locking (GAP-13). |
| RST-08 | Any user / admin revoking a device or session | Unaudited revocation of a device or session | Device or session revocation triggered | Revocation must be recorded as an auditable action | NOT STATED | STATED | Docket p.4 (Sec 5 RG9); Phase 1 NFR-SEC-04, FR-20 | Owner/escalation target not stated (GAP-13). |
| RST-09 | All application users (all roles) | Updating or deleting payment or wallet ledger entries | Attempted UPDATE or DELETE on payment/wallet ledger tables | Blocked; corrections must be new append-only entries referencing the original | NOT STATED | STATED | Docket p.4 (Sec 5 RG10); Phase 1 BR-16, FR-24 | Append-only financial ledger rule (GAP-13). |
| RST-10 | All application users (all roles) | Updating or deleting profile download or view history records | Attempted UPDATE or DELETE on download or view history tables | Blocked; download and view history records are append-only | NOT STATED | STATED | Docket p.4 (Sec 5 RG10); Phase 1 BR-18, FR-06, FR-25 | Append-only history rule (GAP-13). |
| RST-11 | ACT-20 / ROL-10 (Gig worker) & ACT-06 / ROL-06 (Employer) | Two-way gig bidding | Bid/counter-bid initiated from requester to gig worker | Prohibited; gig workers apply to requests and requester accepts or rejects only | NOT STATED | STATED | Docket p.2 (Sec 2); Phase 1 BR-02, FR-16 | One-way bidding rule (GAP-13). |
| RST-12 | ACT-20 / ROL-10 (Gig worker) | Overlapping gig assignment windows for the same worker | New gig assignment window overlaps an existing assignment for the same gig worker | Database rejects overlapping assignment | NOT STATED | STATED | Docket p.8 (Phase 2 B35); Phase 1 BR-06, FR-16 | Enforced in database (GAP-13). |
| RST-13 | ACT-06 / ROL-06 (Employer) | Modelling employer sub-roles in this version | Separate sub-roles such as posting, interviewing, and pipeline roles inside an employer organisation | Explicitly out of scope for this version; note and explain extension plan | NOT STATED | STATED | Docket p.2 (Sec 3); Phase 1 BR-21, BR-48 | Explicit scope exclusion rule (GAP-13, GAP-20). |
| RST-14 | All roles | Overlapping subscription periods for the same licence | New or edited subscription period overlaps an existing period for the same licence | Database constraint or exclusion rule rejects overlap (where engine supports) | NOT STATED | STATED | Docket p.4 (Sec 5 RG10); Phase 1 BR-17, FR-23 | Fallback equivalent enforcement where engine lacks exclusion constraints (GAP-13). |
| RST-15 | All roles | Storing zero or negative licence limits | Licence insert/update with `max_users <= 0` or `max_devices_per_user <= 0` | Check constraint rejects row | NOT STATED | STATED | Docket p.4 (Sec 5 RG9); Phase 1 BR-13, FR-19 | Positive-integer check constraint rule (GAP-13). |

---

## 5. Links

| Actor | Stakeholder | Roles held | Edge profile | Restrictions applying |
| --- | --- | --- | --- | --- |
| ACT-01 | STK-07 | ROL-01 | NONE | RST-01, RST-06, RST-07, RST-08, RST-09, RST-10, RST-14, RST-15 |
| ACT-02 | STK-07 | ROL-02 | NONE | RST-01, RST-06, RST-07, RST-08, RST-09, RST-10, RST-14, RST-15 |
| ACT-03 | STK-07 | ROL-03 | NONE | RST-01, RST-06, RST-07, RST-08, RST-09, RST-10, RST-14, RST-15 |
| ACT-04 | NONE | ROL-04 | NONE | RST-01 |
| ACT-05 | STK-02 | ROL-05 | NONE | RST-01, RST-06, RST-07, RST-08, RST-09, RST-10 |
| ACT-06 | STK-03 | ROL-06 | NONE | RST-01, RST-04, RST-06, RST-07, RST-08, RST-09, RST-10, RST-11, RST-13, RST-14, RST-15 |
| ACT-07 | STK-04 | ROL-07 | NONE | RST-01, RST-02, RST-04, RST-05, RST-06, RST-07, RST-08, RST-09, RST-10 |
| ACT-08 | STK-05 | ROL-08 | NONE | RST-01, RST-03, RST-04, RST-06, RST-07, RST-08, RST-09, RST-10 |
| ACT-09 | STK-06 | ROL-09 | NONE | RST-01, RST-06, RST-07, RST-08, RST-09, RST-10 |
| ACT-10 | NONE | NONE | EDG-01 | RST-09 |
| ACT-11 | NONE | NONE | EDG-02 | NONE |
| ACT-12 | NONE | NONE | EDG-03 | NONE |
| ACT-13 | NONE | NONE | EDG-04 | NONE |
| ACT-14 | STK-01 | NONE | EDG-05 | NONE |
| ACT-15 | NONE | NONE | EDG-06 | NONE |
| ACT-16 | NONE | NONE | EDG-07 | NONE |
| ACT-17 | NONE | NONE | EDG-08 | NONE |
| ACT-18 | NONE | NONE | EDG-09 | NONE |
| ACT-19 | NONE | NONE | EDG-10 | NONE |
| ACT-20 | STK-08 | ROL-10 | NONE | RST-01, RST-06, RST-07, RST-08, RST-09, RST-10, RST-11, RST-12 |

---

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| GAP-01 | NOT STATED — Source Docket version and publication date | Sec 1 (Document details) | What is the official version number and publication date of Talentra-Database-Design-Hackathon-Docket.pdf? | NOT STATED | NOT STATED |
| GAP-02 | NOT STATED — Stakeholder influence ratings (High/Medium/Low) | STK-01 to STK-08 (Influence) | What influence rating applies to each stakeholder? | NOT STATED | NOT STATED |
| GAP-03 | NOT STATED — Stakeholder review and communication needs | STK-01 to STK-08 (Review / comm. need) | What review cadence and communication needs apply to each stakeholder? | NOT STATED | NOT STATED |
| GAP-04 | NOT STATED — Gig worker omitted from Docket Sec 1 stakeholders and Sec 3 actors | STK-08, ACT-20, ROL-10 | Should Gig worker be formally listed as a stakeholder (Sec 1) and actor (Sec 3) with a separate RBAC role distinct from Candidate? | NOT STATED | NOT STATED |
| GAP-05 | NOT STATED — Frequency of use for all 20 actors | ACT-01 to ACT-20 (Frequency of use) | What expected frequency of use applies to each person actor, external system, and scheduled job? | NOT STATED | NOT STATED |
| GAP-06 | NOT STATED — Goals, core tasks, and responsibilities for ACT-01, ACT-02, ACT-03, ACT-04, and ACT-09 | ACT-01..04, ACT-09 (Primary goal, Core tasks) | What are the specific primary goals and core tasks of Super Admin, Admin, Account Admin, Guest, and Placement Officer (TPO)? | NOT STATED | NOT STATED |
| GAP-07 | NOT STATED — Exact Role-Permission matrix across all 10 roles | Sec 4.2 (G2, inferred rows) | What exact View/Create/Edit/Approve/Delete permissions apply to each role across every module and feature? | NOT STATED | NOT STATED |
| GAP-08 | NOT STATED — Role inheritance hierarchy | ROL-01 to ROL-10 (Parent / inherits) | Does any role inherit privileges from another (e.g., Super Admin inheriting Admin)? | NOT STATED | NOT STATED |
| GAP-09 | NOT STATED — Auth/session rules (MFA, SSO, OTP) and Guest session rules | ROL-01 to ROL-10 (Auth / session constraint) | Are MFA, SSO, or OTP required for any role, and what session rules apply to Guest (ROL-04)? | NOT STATED | NOT STATED |
| GAP-10 | NOT STATED — Licence and device limit applicability per role and numeric limits per plan | ROL-04, ROL-05, ROL-08, ROL-09, ROL-10 (Licence / device limit rule) | Which roles require subscription licences, and what numeric max users / max devices per user apply per plan? | NOT STATED | NOT STATED |
| GAP-11 | NOT STATED — External boundary ownership, failure/outage impact, idempotency, and audit rules | EDG-01 to EDG-09 (Failure / outage impact) | What happens when each external system is unavailable, who owns the data, and how are duplicate events prevented? | NOT STATED | NOT STATED |
| GAP-12 | NOT STATED — Data retention scheduler numeric durations and failure impact | EDG-10, ACT-19 (Failure / outage impact) | What numeric retention durations (months/years) apply per entity and what is the impact if the retention job fails? | NOT STATED | NOT STATED |
| GAP-13 | NOT STATED — Escalation and audit owners for all 15 restriction rules | RST-01 to RST-15 (Escalation / audit owner) | Which role or team owns escalation and audit review when each restriction rule is violated? | NOT STATED | NOT STATED |
| GAP-14 | CONFLICTING — Blocking lists priority (mandatory core workflow/rule vs Tier 2 expected) | RST-04, G2 (ROL-05 / FEA-12) | Are blocking lists mandatory (Tier 1/core rule per Docket p.2) or expected with justifiable omission (Tier 2 per Docket p.3)? | NOT STATED | NOT STATED |
| GAP-15 | NOT STATED — Max audit message body length for external messaging provider | EDG-06, ACT-15 | What maximum notification message body length may be stored for audit purposes? | NOT STATED | NOT STATED |
| GAP-16 | NOT STATED — Missing referenced Docket Sections 8, 10, and 12 | Source references affecting Analytics/Admin/Security | Where are Sections 8 (KPIs), 10 (latency method & RTO), and 12 (laptop-scale loading rules)? | NOT STATED | NOT STATED |
| GAP-17 | CONFLICTING — Module phase and owner mismatches affecting governance responsibilities | MOD-01, MOD-02, MOD-04..07, MOD-09..11 (Phase 1 GAP-02..08, GAP-43, GAP-44) | Which phase and team member owns each module across Phases 1–5 (e.g., Administration shared items in Phase 2 vs Phase 4; Phase 5 reassignments)? | NOT STATED | NOT STATED |
| GAP-18 | NOT STATED — Enforcement layer ambiguity (Database vs Access layer) | Sec 4.2 (G2 Enforcement layer) | Which privileges must be enforced strictly inside PostgreSQL/MySQL vs the access layer? | NOT STATED | NOT STATED |
| GAP-19 | NOT STATED — Total user count across non-candidate actor types | STK-02..08, ACT-01..09, ACT-20 | What are the expected user counts for employers, recruiters, consultants, admins, TPOs, guests, and gig workers (Docket states 10M candidate profiles only)? | NOT STATED | NOT STATED |
| GAP-20 | NOT STATED — Employer sub-role future extension model | ROL-06, RST-13 | Which future sub-roles inside an employer organisation (beyond posting, interviewing, pipeline examples) should the extension plan anticipate? | NOT STATED | NOT STATED |

---

## 7. Text left out

| Source | What it covers | Why it was left out |
| --- | --- | --- |
| Docket p.1 (Cover) | Hackathon duration (2 days), team size (3–5), engine choice (PostgreSQL or MySQL), confidentiality notice | Project administration, not stakeholder/persona/role data. |
| Docket p.3 (Sec 4) | Competitive coverage benchmark (Naukri, Monster, LinkedIn) | Evaluation requirement for data domains, not an actor, persona, or role. |
| Docket p.4 (Sec 5 RG1, RG3, RG5, RG7, RG8) | Detailed column naming, standard domains, nullability, multilingual fallback, and physical object naming rules | Physical database design standards; only access, audit, licensing, and ledger governance rules were extracted into G1–G3. |
| Docket p.5 (Sec 6 Environment and Sizing) | Laptop hardware specs (RAM, CPU, SSD), laptop/full-scale row counts, extrapolation method, synthetic data generator | Infrastructure and performance-testing requirements, not stakeholders, personas, or roles. |
| Docket p.6–11 (Sec 7 Delivery Plan) | Detailed milestone checklists (B1–B82) except rules affecting RBAC, effective-dated recruiter mapping, consultant openness, gig window overlap, and shared-item ownership | Project schedule / task backlog. |
| Docket p.12 | "Good luck" closing message | Non-requirement closing text. |

---

## 8. Words and short forms

| Term | Meaning in this project |
| --- | --- |
| OSG | Output Schema Graph, the structured template used for this Phase 2 deliverable. |
| RBAC | Role-Based Access Control; enforcing permissions by role in the database or access layer. |
| TPO | Training and Placement Officer (Placement Officer actor, ACT-09 / ROL-09). |
| STK / ACT / EDG / ROL / RST / GAP | Unique sequential ID prefixes for Stakeholders, Actors, Edge/System Actor Profiles, Roles, Restrictions, and Gaps. |
| MFA / SSO / OTP | Multi-Factor Authentication, Single Sign-On, and One-Time Password sign-in methods (all NOT STATED in source). |
| append-only | Storage rule allowing inserts only and prohibiting updates/deletes by application users (audit trail, payment/wallet ledgers, download/view history). |
| effective-dated | Record tracking validity over time via start/end dates, required for recruiter-to-organisation mapping (Docket p.8 B34). |
| one-way bidding | Gig marketplace rule where gig workers apply to gig requests and requesters accept or reject; bids do not flow in both directions (Docket p.2 Sec 2). |
| sub-role exclusion | Explicit Docket rule excluding separate sub-roles inside an employer organisation (e.g. posting, interviewing, pipeline) for this version. |
| Tier 1 / Tier 2 / Tier 3 | Data domain priority tiers in Docket Section 4: Mandatory (Tier 1), Expected (Tier 2), Optional (Tier 3). |
| MOD / FEA / BR / WF / ENT | Phase 1 Requirement Analysis Docket ID prefixes for Modules, Features, Business Rules, Workflows, and Entities. |
| UTC | Coordinated Universal Time; required storage standard for timestamps. |

---

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-12-31 | First version | 63 core items added (8 STK, 20 ACT, 10 EDG, 10 ROL, 15 RST: 48 STATED, 14 INFERRED, 1 CONFLICTING); 53 G2 Role-Permission rows; 20 GAP rows | Initial Phase 2 OSG populated strictly from Talentra Hackathon Docket PDF and approved Phase 1 v1.2 output | Gemini Helium (Medium), phase2_final_v1.0 |