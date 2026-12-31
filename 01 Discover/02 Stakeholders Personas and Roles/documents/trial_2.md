# Stakeholders, Personas and Roles: Output Schema Graph (OSG)

Version 1.0 · Date: 2026-12-31 · Filled Phase 2 OSG (`phase2_trial_2`).

## 1. Document details

| Detail | Value |
| --- | --- |
| Project | Talentra |
| Phase | Stage 1 (Discover) · Phase 2 (Stakeholders, Personas and Roles) |
| Source documents | Talentra-Database-Design-Hackathon-Docket.pdf (version NOT STATED, date NOT STATED); 5 Requirement Analysis Docket - Talentra v1.2.docx (v1.2 PROVISIONAL, 2026-12-31) |
| OSG version used | 1.0 · Date: 2026-12-31 |
| Prepared by | Gemini Helium (Medium), phase2_trial_2 |
| Reviewed by | NOT REVIEWED |
| Document version | 1.0 |

## 2. Stakeholders, Personas and Roles in numbers

Talentra serves candidates, gig workers, employers, recruiters, consultants, placement officers (TPOs), and administrators alongside nine external system boundaries and one inferred data retention scheduler. Core access boundaries enforce database/access-layer RBAC, company-scoped recruiter visibility, consultant-open job scoping, candidate blocking invisibility, no proxy candidate registration, positive-integer licence/device limits, and append-only audit, ledger, and history records. The biggest open gaps are unstated goals/permissions/escalation owners for administrative, Guest, and TPO actors, missing external boundary failure/idempotency/ownership/audit rules, omitted Auditor/Support/Regulator roles, unstated usage frequencies and auth methods (OTP/SSO/MFA), and the conflicting Tier 2 vs. mandatory core status of candidate blocking lists.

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
| Q9 | Restrictions & Escalation rules (RST) | 13 |
| Q10 | Total core items (Q1 + Q5 + Q6 + Q7 + Q9) | 61 |
| Q11 | Core items STATED | 46 |
| Q12 | Core items INFERRED | 14 |
| Q13 | Core items CONFLICTING | 1 |
| Q14 | Open gaps (GAP) | 16 |

## 3. Group A: People, Systems and Personas

### 3.1 Stakeholders (P1)

| ID | Stakeholder | Type | Interest / concern | Influence | Key expectations | Review / comm. need | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| STK-01 | Northbridge Workforce Systems | Internal | Consolidate legacy systems with inconsistent data, establish single view of hiring pipeline, improve candidate retention, grow primary gig revenue category, and operate at full scale (10M profiles, 1M jobs, 100M applications) | High | Operational and analytical database resolving legacy inconsistency, meeting stated NFRs, and exceeding Naukri, Monster, and LinkedIn profile coverage | Panel defence review of schema design, integration boundary table, compliance table, extrapolation model, and security design note | STATED | Docket p.1 (Cover), p.2 (Sec 1–2), p.3 (Sec 4), p.5 (Sec 6); Phase 1 STK-01, BRQ-01–BRQ-06 | Operating company and hackathon sponsor; influence level not formally rated in docket (see GAP-04). |
| STK-02 | Candidates | End user | Job search, profile building, resume creation, self-assessment, application tracking, privacy/consent, blocking unwanted parties, alerts, and support | Medium | Unified profile/application workflow, visibility protection against blocked parties, and multilingual UTF-8 support | NOT STATED | STATED | Docket p.2 (Sec 1–3), p.3 (Sec 4); Phase 1 STK-02 | Permanent and temporary job seekers; influence level not formally rated in docket (see GAP-04); comm. need NOT STATED (see GAP-05). |
| STK-03 | Employers | External | Organisation verification, posting jobs and gig requests, screening questionnaires, pipeline management, consultant approval, wallet/subscriptions, and rating completed gigs | High | Reliable single pipeline view, verified organisation records, controlled seat/device licences, and external gig fulfilment reconciliation | NOT STATED | STATED | Docket p.2 (Sec 1–2), p.3 (Sec 4); Phase 1 STK-03 | Also act as requesters in gig workflows; influence level not formally rated in docket (see GAP-04); comm. need NOT STATED (see GAP-05). |
| STK-04 | Recruiters | External | Sourcing candidates, viewing/acting on assigned company job requirements, bulk outreach, and downloading candidate profiles | Medium | Accurate company-scoped job access via effective-dated mapping, credit-tracked downloads/outreach, and clear blocking exclusions | NOT STATED | STATED | Docket p.2 (Sec 1–3), p.3 (Sec 4); Phase 1 STK-04 | Staffing/company recruiters mapped to organisations; influence level not formally rated (see GAP-04); comm. need NOT STATED (see GAP-05). |
| STK-05 | Consultants | External | Freelance recruiting in consultant marketplace, requesting to source for consultant-open jobs, and submitting candidate shortlists | Medium | Clear visibility of consultant-open job requirements and timely employer acceptance/decline decisions | NOT STATED | STATED | Docket p.2 (Sec 1–3), p.3 (Sec 4); Phase 1 STK-05 | Freelance recruiters; influence level not formally rated (see GAP-04); comm. need NOT STATED (see GAP-05). |
| STK-06 | Placement officers | External | Campus and fresher hiring placement oversight (TPO) | Low | NOT STATED | NOT STATED | STATED | Docket p.2 (Sec 1, Sec 3); Phase 1 STK-06 | Exact expectations/duties not stated in source (see GAP-02, GAP-04, GAP-05). |
| STK-07 | Administrators | Internal | Platform and account governance, user/role/licence management, audit trail oversight, and organisation verification | High | Enforced DB/access-layer RBAC, append-only audit trail, session/device limit controls, and clear account hierarchy | NOT STATED | STATED | Docket p.2 (Sec 1, Sec 3), p.3 (Sec 4); Phase 1 STK-07 | Covers Super Admin, Admin, and Account Admin; exact duties/comm. needs NOT STATED (see GAP-02, GAP-04, GAP-05). |
| STK-08 | Gig workers | End user | Participating in short-duration, project-based gig requests with separate availability, service offerings, charge rates, and external earnings tracking | Medium | Separate gig worker profile, one-way application workflow, non-overlapping assignments, and reconciled earnings references | NOT STATED | INFERRED | Docket p.2 (Sec 2), p.3 (Sec 4); Phase 1 STK-08 | Inferred because Gig Work is the primary revenue category with a distinct profile, though omitted from Docket Sec 1 stakeholder list (see GAP-01, GAP-04, GAP-05). |

### 3.2 Actors and Personas (P2)

| ID | Actor / Persona | Actor type | Roles held | Primary goal | Frequency of use | Core tasks / touchpoints | Pain points & constraints | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ACT-01 | Super Admin | Person | ROL-01 | NOT STATED | NOT STATED | NOT STATED | Exact responsibilities and governance scope not stated; sensitive actions must be recorded in append-only audit trail | STATED | Docket p.2 (Sec 3); Phase 1 ACT-01 | Goal, frequency, and core tasks not detailed in source (see GAP-02, GAP-06). |
| ACT-02 | Admin | Person | ROL-02 | NOT STATED | NOT STATED | NOT STATED | Exact responsibilities and hierarchy vs Super Admin not stated; sensitive actions must be audited | STATED | Docket p.2 (Sec 3); Phase 1 ACT-02 | Goal, frequency, and core tasks not detailed in source (see GAP-02, GAP-06). |
| ACT-03 | Account Admin | Person | ROL-03 | NOT STATED | NOT STATED | NOT STATED | Linked to Account and organisation domain; exact capabilities and device-revocation authority not detailed | STATED | Docket p.2 (Sec 3), p.3 (Sec 4); Phase 1 ACT-03 | Goal, frequency, and core tasks not detailed in source (see GAP-02, GAP-06). |
| ACT-04 | Guest | Person | ROL-04 | NOT STATED | NOT STATED | NOT STATED | Exact unauthenticated read/browse permissions not stated in source | STATED | Docket p.2 (Sec 3); Phase 1 ACT-04 | Goal, frequency, and core tasks not detailed in source (see GAP-02, GAP-06). |
| ACT-05 | Candidate | Person | ROL-05 | Register, log in, build profile and resume, self-assess, search and apply for jobs, block parties | NOT STATED | Registration, login, profile building, resume creation, self-assessment, job search/application, blocking users/companies, notification preferences, support tickets/FAQs | Low retention on existing channels; legacy inconsistent formats; duplicate email rejected; consent required; blocked parties must not see candidate; resume/self-assessment/blocking Tier 2 vs core conflicts | STATED | Docket p.2 (Sec 1–3), p.3 (Sec 4); Phase 1 ACT-05 | Permanent and temporary candidates only; gig workers modelled separately as ACT-20. Frequency NOT STATED (see GAP-06). |
| ACT-06 | Employer | Person | ROL-06 | Register/verify organisation, post jobs/gigs, manage applications/consultants, recharge wallet, rate gigs | NOT STATED | Org registration/verification, job posting, questionnaire attachment, pipeline stage updates, consultant accept/decline, gig request posting, gig application accept/reject, gig favourite/blacklist, handoff & rating, wallet recharge/credit consumption, profile downloads, support tickets | No single pipeline view in legacy systems; employer sub-roles out of scope for v1; gig fulfilment runs externally; non-overlapping subscription periods; append-only wallet ledger | STATED | Docket p.2 (Sec 1–3), p.3 (Sec 4); Phase 1 ACT-06 | Also referred to as requester in gig workflows. Frequency NOT STATED (see GAP-06). |
| ACT-07 | Recruiter | Person | ROL-07 | View/act on assigned company job requirements, source candidates, bulk outreach, download profiles | NOT STATED | Search/shortlist candidates, bulk outreach batches, consume credits, record profile download history, view/act on assigned company job requirements | Restricted strictly to assigned company's requirements via effective-dated mapping; cannot register candidates on their behalf; cannot see candidates who blocked them; subject to licence device limits | STATED | Docket p.2 (Sec 2–3), p.3 (Sec 4), p.8 (B34); Phase 1 ACT-07 | Frequency NOT STATED (see GAP-06). |
| ACT-08 | Consultant | Person | ROL-08 | Request to source and work on job requirements open to consultants | NOT STATED | View consultant-open jobs, submit sourcing requests, source and shortlist candidates, execute bulk outreach once approved | Restricted strictly to requirements marked open to consultants; requires employer acceptance to source; cannot see candidates who blocked them | STATED | Docket p.2 (Sec 2–3), p.3 (Sec 4), p.9 (B46); Phase 1 ACT-08 | Freelance recruiter in consultant marketplace. Frequency NOT STATED (see GAP-06). |
| ACT-09 | Placement Officer (TPO) | Person | ROL-09 | NOT STATED | NOT STATED | NOT STATED | Exact permissions, campus scoping, and duties not detailed in source | STATED | Docket p.2 (Sec 3); Phase 1 ACT-09 | Goal, frequency, and core tasks not detailed in source (see GAP-02, GAP-06). |
| ACT-10 | Payment gateway | External system | NOT APPLICABLE | Process payment transactions and return status/references | NOT STATED | Payment order processing, refund status updates, transaction reference exchange | Does not store card or bank data in Talentra; failure/idempotency/ownership/audit rules are participant decisions | STATED | Docket p.5 (Sec 6); Phase 1 ACT-10 | Integration boundary. Frequency NOT STATED (see GAP-06). |
| ACT-11 | Identity verification service | External system | NOT APPLICABLE | Perform national identity checks and return verification outcome/token | NOT STATED | National identity check request and tokenised outcome response | Raw identity numbers must not be stored in clear text; failure/idempotency/ownership/audit rules are participant decisions | STATED | Docket p.5 (Sec 6); Phase 1 ACT-11 | Integration boundary. Frequency NOT STATED (see GAP-06). |
| ACT-12 | Company registration and tax verification service | External system | NOT APPLICABLE | Verify employer registration and tax identifiers | NOT STATED | Lookup and verification status response for employer tax/registration IDs | Stores verification status and lookup identifiers only; failure/idempotency/ownership/audit rules are participant decisions | STATED | Docket p.5 (Sec 6); Phase 1 ACT-12 | Integration boundary. Frequency NOT STATED (see GAP-06). |
| ACT-13 | Gig fulfilment system | External system | NOT APPLICABLE | Execute gig fulfilment and provide reconciled status and earnings | NOT STATED | Receive accepted gig handoff; return assignment status and estimated/total/projected earnings references | Talentra does not run fulfilment internally; failure/idempotency/ownership/audit rules are participant decisions | STATED | Docket p.2 (Sec 2), p.5 (Sec 6); Phase 1 ACT-13 | Integration boundary. Frequency NOT STATED (see GAP-06). |
| ACT-14 | Legacy job and candidate systems | External system | NOT APPLICABLE | Provide migration and periodic sync data | NOT STATED | Source of migration and periodic sync for legacy job requirements, candidate profiles, and applications | Inconsistent legacy formats; ETL is out of scope for hackathon; sync direction per field and conflict rules are participant decisions | STATED | Docket p.2 (Sec 1), p.5 (Sec 6); Phase 1 ACT-14 | Integration boundary. Frequency NOT STATED (see GAP-06). |
| ACT-15 | Messaging and notification providers | External system | NOT APPLICABLE | Deliver email, SMS, and messaging app notifications | NOT STATED | Outbound notification/job alert delivery and delivery status callbacks | Does not store message bodies longer than required for audit (max length NOT STATED); failure/idempotency/ownership/audit rules are participant decisions | STATED | Docket p.2 (Sec 2), p.5 (Sec 6); Phase 1 ACT-15 | Integration boundary. Frequency NOT STATED (see GAP-06). |
| ACT-16 | Social sharing platform | External system | NOT APPLICABLE | Receive outbound share links | NOT STATED | Outbound link shares; internal share event logging | Stores share events only, not external post content; failure/idempotency/ownership/audit rules are participant decisions | STATED | Docket p.5 (Sec 6); Phase 1 ACT-16 | Integration boundary. Frequency NOT STATED (see GAP-06). |
| ACT-17 | Mapping and geolocation service | External system | NOT APPLICABLE | Provide optional coordinates and place references | NOT STATED | Optional geocoding/place reference lookup | Optional integration boundary; failure/idempotency/ownership/audit rules are participant decisions | STATED | Docket p.5 (Sec 6); Phase 1 ACT-17 | Integration boundary. Frequency NOT STATED (see GAP-06). |
| ACT-18 | Company review and salary data provider | External system | NOT APPLICABLE | Provide reference company review and salary benchmark data | NOT STATED | Reference data refresh with source attribution and refresh date | Reference only; failure/idempotency/ownership/audit rules are participant decisions | STATED | Docket p.5 (Sec 6); Phase 1 ACT-18 | Integration boundary. Frequency NOT STATED (see GAP-06). |
| ACT-19 | Data retention scheduler | Scheduled job | NOT APPLICABLE | Enforce candidate data retention, inactivity cleanup, and deletion-on-request rules | NOT STATED | Scheduled retention/cleanup run per entity retention rule | Exact retention periods (months/years) and schedule cadence NOT STATED | INFERRED | Docket p.4 (Sec 5 RG4); Phase 1 ACT-19 | Inferred because Docket states retention rules are implemented in the schema or in a scheduled process (see GAP-06, GAP-13). |
| ACT-20 | Gig worker | Person | ROL-10 | Maintain separate gig worker profile, availability, service offerings, and charge rates; apply to gig requests (one-way) | NOT STATED | Manage gig worker profile, availability, service offerings, charge rates, and gig projects; submit one-way gig applications | Separate profile from permanent/temporary candidates; one-way bidding only; non-overlapping gig assignment windows enforced by DB; fulfilment and earnings external; omitted from Docket Sec 3 actors list | INFERRED | Docket p.2 (Sec 2), p.3 (Sec 4), p.8 (B35); Phase 1 ACT-20 | Inferred separate actor and linked to inferred ROL-10 (see GAP-01, GAP-06). |

### 3.3 Edge and System Actors (P3)

| ID | Actor / System | Category | Trigger / interaction event | Data exchanged / read | Failure / outage impact | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| EDG-01 | Payment gateway | External provider | Wallet recharge, subscription payment order, or refund event | Transaction references, payment status, amounts, currency codes (no card or bank data) | NOT STATED | STATED | Docket p.5 (Sec 6); Phase 1 ACT-10 | Failure behaviour, idempotency, ownership, and audit are participant decisions (see GAP-07). |
| EDG-02 | Identity verification service | External provider | National identity check initiated during verification | Verification outcome and token (no raw identity numbers in clear text) | NOT STATED | STATED | Docket p.5 (Sec 6); Phase 1 ACT-11 | Failure behaviour, idempotency, ownership, and audit are participant decisions (see GAP-07). |
| EDG-03 | Company registration and tax verification service | External provider | Employer registration/tax verification triggered | Verification status and lookup registration/tax identifiers | NOT STATED | STATED | Docket p.5 (Sec 6); Phase 1 ACT-12 | Failure behaviour, idempotency, ownership, and audit are participant decisions (see GAP-07). |
| EDG-04 | Gig fulfilment system | External provider | Accepted gig handoff and periodic status/earnings reconciliation | Handoff reference, assignment status, and reconciled earnings (estimated, total, projected) | NOT STATED | STATED | Docket p.2 (Sec 2), p.5 (Sec 6); Phase 1 ACT-13 | Failure behaviour, idempotency, ownership, and audit are participant decisions (see GAP-07). |
| EDG-05 | Legacy job and candidate systems | External provider | Initial migration and periodic sync event | Legacy job requirements, candidate profiles, and applications | NOT STATED | STATED | Docket p.2 (Sec 1), p.5 (Sec 6); Phase 1 ACT-14 | Sync direction per field, conflict rule, failure behaviour, idempotency, and audit are participant decisions (see GAP-07). |
| EDG-06 | Messaging and notification providers | External provider | Notification, job alert, or outreach dispatch event | Delivery status and user notification preferences (no message body longer than required for audit) | NOT STATED | STATED | Docket p.2 (Sec 2), p.5 (Sec 6); Phase 1 ACT-15 | Max audit body length NOT STATED; failure/idempotency/ownership/audit are participant decisions (see GAP-07, GAP-14). |
| EDG-07 | Social sharing platform | External provider | User shares a platform link externally | Outbound link and internal share event metadata (no external post content) | NOT STATED | STATED | Docket p.5 (Sec 6); Phase 1 ACT-16 | Failure behaviour, idempotency, ownership, and audit are participant decisions (see GAP-07). |
| EDG-08 | Mapping and geolocation service | External provider | Location coordinate or place reference lookup (optional) | Latitude/longitude coordinates and place references | NOT STATED | STATED | Docket p.5 (Sec 6); Phase 1 ACT-17 | Optional boundary; failure/idempotency/ownership/audit are participant decisions (see GAP-07). |
| EDG-09 | Company review and salary data provider | External provider | Reference data refresh | Company review and salary benchmark reference data with source attribution and refresh date | NOT STATED | STATED | Docket p.5 (Sec 6); Phase 1 ACT-18 | Reference only; failure/idempotency/ownership/audit are participant decisions (see GAP-07). |
| EDG-10 | Data retention scheduler | Scheduled job | Scheduled retention check or deletion-on-request trigger | Candidate/operational entity retention timestamps and deletion/archival state | NOT STATED | INFERRED | Docket p.4 (Sec 5 RG4); Phase 1 ACT-19 | Inferred from retention rule stating schema or scheduled process; cadence and retention duration NOT STATED (see GAP-06, GAP-13). |

## 4. Group B: Roles, Permissions and Governance

### 4.1 Roles and Hierarchy (G1)

| ID | Role | Scope | Parent / inherits | Sub-role exclusion note | Auth / session constraint | Licence / device limit rule | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ROL-01 | Super Admin | Whole system | None | NOT APPLICABLE | Password hashing referenced (B78); OTP/SSO/MFA NOT STATED; sessions record device_id, start, last_activity, end; expired/revoked excluded | Positive-integer max_users and max_devices_per_user per licence; excess login blocked & audited; numeric limits NOT STATED | INFERRED | Docket p.2 (Sec 3), p.4 (Sec 5 RG9), p.11 (B78); Phase 1 ROL-01 | Inferred role entry because Docket lists Super Admin as an actor and requires RBAC (see GAP-02, GAP-10, GAP-11). |
| ROL-02 | Admin | Whole system | None | NOT APPLICABLE | Password hashing referenced (B78); OTP/SSO/MFA NOT STATED; sessions record device_id, start, last_activity, end; expired/revoked excluded | Positive-integer max_users and max_devices_per_user per licence; excess login blocked & audited; numeric limits NOT STATED | INFERRED | Docket p.2 (Sec 3), p.4 (Sec 5 RG9), p.11 (B78); Phase 1 ROL-02 | Inferred role entry; hierarchy vs Super Admin NOT STATED (see GAP-02, GAP-10, GAP-11). |
| ROL-03 | Account Admin | Organisation | None | NOT APPLICABLE | Password hashing referenced (B78); OTP/SSO/MFA NOT STATED; sessions record device_id, start, last_activity, end; expired/revoked excluded | Positive-integer max_users and max_devices_per_user per licence; excess login blocked & audited; numeric limits NOT STATED | INFERRED | Docket p.2 (Sec 3), p.3 (Sec 4), p.4 (Sec 5 RG9); Phase 1 ROL-03 | Inferred role entry linked to account/organisation domain; exact duties NOT STATED (see GAP-02, GAP-10, GAP-11). |
| ROL-04 | Guest | Whole system | None | NOT APPLICABLE | NOT STATED | NOT APPLICABLE | INFERRED | Docket p.2 (Sec 3); Phase 1 ROL-04 | Inferred role entry; exact unauthenticated access boundaries NOT STATED (see GAP-02). |
| ROL-05 | Candidate | Self-only | None | NOT APPLICABLE | Password hashing referenced (B78); OTP/SSO/MFA NOT STATED; sessions record device_id, start, last_activity, end; expired/revoked excluded | Positive-integer max_users and max_devices_per_user per licence; excess login blocked & audited; numeric limits NOT STATED | INFERRED | Docket p.2 (Sec 2–3), p.4 (Sec 5 RG9); Phase 1 ROL-05 | Inferred role entry; permanent and temporary candidates only (gig workers use ROL-10). |
| ROL-06 | Employer | Organisation | None | Sub-roles inside an employer organisation (e.g., posting, interviewing, pipeline) are explicitly out of scope for v1; design must explain future extension (BR-21, BR-48) | Password hashing referenced (B78); OTP/SSO/MFA NOT STATED; sessions record device_id, start, last_activity, end; expired/revoked excluded | Positive-integer max_users and max_devices_per_user per licence; excess login blocked & audited; numeric limits NOT STATED | INFERRED | Docket p.2 (Sec 2–3), p.4 (Sec 5 RG9); Phase 1 ROL-06 | Inferred role entry; also acts as requester in gig workflows. |
| ROL-07 | Recruiter | Organisation | None | Sub-roles inside an employer organisation are explicitly out of scope for v1 (BR-21, BR-48); recruiters are mapped via effective-dated mapping | Password hashing referenced (B78); OTP/SSO/MFA NOT STATED; sessions record device_id, start, last_activity, end; expired/revoked excluded | Positive-integer max_users and max_devices_per_user per licence; excess login blocked & audited; numeric limits NOT STATED | INFERRED | Docket p.2 (Sec 2–3), p.4 (Sec 5 RG9), p.8 (B34); Phase 1 ROL-07 | Inferred role entry; scoped to assigned company's job requirements only. |
| ROL-08 | Consultant | Consultant-open | None | NOT APPLICABLE | Password hashing referenced (B78); OTP/SSO/MFA NOT STATED; sessions record device_id, start, last_activity, end; expired/revoked excluded | Positive-integer max_users and max_devices_per_user per licence; excess login blocked & audited; numeric limits NOT STATED | INFERRED | Docket p.2 (Sec 2–3), p.4 (Sec 5 RG9), p.9 (B46); Phase 1 ROL-08 | Inferred role entry; scoped to job requirements open to consultants only. |
| ROL-09 | Placement Officer (TPO) | Organisation | None | NOT APPLICABLE | Password hashing referenced (B78); OTP/SSO/MFA NOT STATED; sessions record device_id, start, last_activity, end; expired/revoked excluded | Positive-integer max_users and max_devices_per_user per licence; excess login blocked & audited; numeric limits NOT STATED | INFERRED | Docket p.2 (Sec 3), p.4 (Sec 5 RG9); Phase 1 ROL-09 | Inferred role entry; exact scope and permissions NOT STATED (see GAP-02). |
| ROL-10 | Gig worker | Self-only | None | NOT APPLICABLE | Password hashing referenced (B78); OTP/SSO/MFA NOT STATED; sessions record device_id, start, last_activity, end; expired/revoked excluded | Positive-integer max_users and max_devices_per_user per licence; excess login blocked & audited; numeric limits NOT STATED | INFERRED | Docket p.2 (Sec 2), p.3 (Sec 4); Phase 1 ROL-10 | Inferred separate role for gig worker profile; omitted from Docket Sec 3 actors list (see GAP-01). |

### 4.2 Role-Permission Matrix (G2)

| Role | Module / Feature | Permission | Enforcement layer | Data / row scoping rule | Audit required | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ROL-01 | MOD-01 / FEA-01 | View, Create, Edit, Delete | Database | Whole system | Yes | INFERRED | Docket p.2 (Sec 3); Phase 1 G2 | Exact matrix NOT STATED (see GAP-02). |
| ROL-01 | MOD-01 / FEA-02 | View, Create, Edit, Delete | Database | Whole system | Yes | INFERRED | Docket p.2 (Sec 3); Phase 1 G2 | Exact matrix NOT STATED (see GAP-02). |
| ROL-01 | MOD-04 / FEA-10 | View, Create, Edit, Approve, Delete | Database | Whole system | Yes | INFERRED | Docket p.2 (Sec 3); Phase 1 G2 | Exact matrix NOT STATED (see GAP-02). |
| ROL-01 | MOD-04 / FEA-11 | View | Database | Whole system (append-only audit log; no Update/Delete) | Yes | STATED | Docket p.2 (Sec 3), p.4 (Sec 5 RG4); Phase 1 G2 | Read-only audit trail access. |
| ROL-01 | MOD-07 / FEA-19 | View, Create, Edit, Approve | Database | Whole system | Yes | INFERRED | Docket p.2 (Sec 3), p.4 (Sec 5 RG9); Phase 1 G2 | Exact matrix NOT STATED (see GAP-02). |
| ROL-01 | MOD-11 / FEA-29 | View | Database | Whole system | No | INFERRED | Docket p.2 (Sec 3), p.6 (Sec 7); Phase 1 G2 | Exact matrix NOT STATED (see GAP-02). |
| ROL-02 | MOD-04 / FEA-10 | View, Edit, Approve | Database | Whole system | Yes | INFERRED | Docket p.2 (Sec 3); Phase 1 G2 | Exact matrix NOT STATED (see GAP-02). |
| ROL-02 | MOD-04 / FEA-11 | View | Database | Whole system (append-only audit log; no Update/Delete) | Yes | INFERRED | Docket p.2 (Sec 3), p.4 (Sec 5 RG4); Phase 1 G2 | Exact matrix NOT STATED (see GAP-02). |
| ROL-02 | MOD-05 / FEA-13 | View, Approve | Database | Whole system | Yes | INFERRED | Docket p.2 (Sec 3), p.3 (Sec 4); Phase 1 G2 | Exact matrix NOT STATED (see GAP-02). |
| ROL-02 | MOD-10 / FEA-28 | View, Create, Edit | Database | Whole system | No | INFERRED | Docket p.2 (Sec 2–3); Phase 1 G2 | Exact matrix NOT STATED (see GAP-02). |
| ROL-03 | MOD-05 / FEA-13 | View, Edit | Database | Own organisation / account | Yes | INFERRED | Docket p.2 (Sec 3), p.3 (Sec 4); Phase 1 G2 | Exact matrix NOT STATED (see GAP-02). |
| ROL-03 | MOD-07 / FEA-19 | View, Edit | Database | Own organisation / account | Yes | INFERRED | Docket p.3 (Sec 4), p.4 (Sec 5 RG9); Phase 1 G2 | Exact matrix NOT STATED (see GAP-02). |
| ROL-03 | MOD-07 / FEA-20 | View, Delete | Database | Own organisation / account (device/session revocation) | Yes | INFERRED | Docket p.4 (Sec 5 RG9); Phase 1 G2 | Revoking device or session is auditable. |
| ROL-04 | MOD-03 / FEA-08 | View | Database | Published job requirements only | No | INFERRED | Docket p.2 (Sec 3); Phase 1 G2 | Guest permissions NOT STATED (see GAP-02). |
| ROL-04 | MOD-10 / FEA-28 | View | Database | Public FAQs only | No | INFERRED | Docket p.2 (Sec 2–3); Phase 1 G2 | Guest permissions NOT STATED (see GAP-02). |
| ROL-05 | MOD-02 / FEA-03 | View, Create, Edit | Database | Own candidate profile only | Yes | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Core candidate workflow. |
| ROL-05 | MOD-02 / FEA-04 | View, Create, Edit, Delete | Database | Own resume versions only | No | INFERRED | Docket p.2 (Sec 2); Phase 1 G2 | Delete permission inferred; Tier 2 vs core conflict noted in Phase 1. |
| ROL-05 | MOD-02 / FEA-05 | View, Create | Database | Own self-assessments only | No | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Tier 2 vs core conflict noted in Phase 1. |
| ROL-05 | MOD-02 / FEA-06 | View, Create | Database | Own course enrolments, completion score, activity log, view history | No | INFERRED | Docket p.3 (Sec 4 Tier 2); Phase 1 G2 | Tier 2 expected domain. |
| ROL-05 | MOD-03 / FEA-08 | View | Database | Published job requirements only | No | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Job search workflow. |
| ROL-05 | MOD-03 / FEA-09 | View, Create | Database | Own job applications only | No | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Submit and track own applications. |
| ROL-05 | MOD-04 / FEA-12 | View, Create, Delete | Database | Own blocking list entries only | Yes | CONFLICTING | Docket p.2 (Sec 2–3), p.3 (Sec 4 Tier 2); Phase 1 G2 | Core workflow/mandatory rule on p.2 vs Tier 2 expected on p.3 (see GAP-09). |
| ROL-05 | MOD-10 / FEA-26 | View, Edit | Database | Own notification/alert/language/privacy preferences | No | STATED | Docket p.2 (Sec 2), p.3 (Sec 4); Phase 1 G2 | Manage own preferences. |
| ROL-05 | MOD-10 / FEA-27 | View, Create | Database | Own community posts/reactions | No | INFERRED | Docket p.3 (Sec 4 Tier 2); Phase 1 G2 | Tier 2 expected domain. |
| ROL-05 | MOD-10 / FEA-28 | View, Create | Database | Own support tickets; public FAQs | No | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Tier 2 vs core conflict noted in Phase 1. |
| ROL-06 | MOD-02 / FEA-06 | View, Create | Database | Own organisation's shortlist and bookmark history; excludes blocking candidates | No | STATED | Docket p.3 (Sec 4 Tier 2); Phase 1 G2 | Employer shortlist/bookmark history. |
| ROL-06 | MOD-03 / FEA-07 | View, Create, Edit | Database | Own organisation's job requirements and questionnaires | Yes | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Job posting and questionnaire creation. |
| ROL-06 | MOD-03 / FEA-09 | View, Edit, Approve | Database | Applications to own organisation's job requirements | Yes | STATED | Docket p.2 (Sec 2), p.3 (Sec 4); Phase 1 G2 | Pipeline progression. |
| ROL-06 | MOD-05 / FEA-13 | View, Create, Edit | Database | Own employer/client organisation | Yes | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Org registration and management. |
| ROL-06 | MOD-06 / FEA-14 | View, Create, Edit | Database | Own organisation's gig requests | Yes | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Gig request management. |
| ROL-06 | MOD-06 / FEA-16 | View, Approve | Database | Applications to own gig requests (accept/reject) | Yes | STATED | Docket p.2 (Sec 2); Phase 1 G2 | One-way gig bidding acceptance. |
| ROL-06 | MOD-06 / FEA-17 | View, Create, Edit, Delete | Database | Own favourite and blacklisted gig workers | No | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Requester-maintained lists. |
| ROL-06 | MOD-06 / FEA-18 | View, Create | Database | Own gig handoff references and ratings | Yes | STATED | Docket p.2 (Sec 2), p.5 (Sec 6); Phase 1 G2 | External fulfilment boundary. |
| ROL-06 | MOD-08 / FEA-21 | View, Approve | Database | Consultant sourcing requests on own job requirements | Yes | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Accept or decline consultant request. |
| ROL-06 | MOD-08 / FEA-22 | View, Create | Database | Own sourcing shortlists and bulk outreach; excludes blocking candidates | Yes | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Consumes wallet credits where applicable. |
| ROL-06 | MOD-09 / FEA-23 | View, Create, Edit | Database | Own organisation's subscriptions and licences | Yes | INFERRED | Docket p.3 (Sec 4); Phase 1 G2 | Exact employer subscription permissions inferred. |
| ROL-06 | MOD-09 / FEA-24 | View, Create | Database | Own organisation's wallet ledger/payments (append-only) | Yes | STATED | Docket p.2 (Sec 2), p.3 (Sec 4); Phase 1 G2 | Recharge and credit consumption. |
| ROL-06 | MOD-09 / FEA-25 | View, Create | Database | Own profile download history (append-only) | Yes | STATED | Docket p.3 (Sec 4); Phase 1 G2 | Credit-deducted download tracking. |
| ROL-06 | MOD-10 / FEA-26 | View, Edit | Database | Own notification/alert/language/privacy preferences | No | STATED | Docket p.3 (Sec 4); Phase 1 G2 | Manage own preferences. |
| ROL-06 | MOD-10 / FEA-28 | View, Create | Database | Own support tickets; public FAQs | No | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Support tickets and FAQs. |
| ROL-07 | MOD-02 / FEA-06 | View, Create | Database | Own shortlist/bookmark history; excludes blocking candidates | No | STATED | Docket p.3 (Sec 4 Tier 2); Phase 1 G2 | Recruiter shortlist/bookmark history. |
| ROL-07 | MOD-03 / FEA-07 | View | Database | Assigned company's job requirements only (effective-dated mapping) | No | STATED | Docket p.2 (Sec 3), p.8 (B34); Phase 1 G2 | Enforced in DB/access layer. |
| ROL-07 | MOD-03 / FEA-09 | View, Edit | Database | Applications to assigned company's job requirements only | Yes | INFERRED | Docket p.2 (Sec 3); Phase 1 G2 | Edit permission inferred for assigned company. |
| ROL-07 | MOD-08 / FEA-22 | View, Create | Database | Assigned company only; excludes blocking candidates | Yes | STATED | Docket p.2 (Sec 2–3); Phase 1 G2 | Cannot register candidates on their behalf. |
| ROL-07 | MOD-09 / FEA-24 | Create | Database | Credit consumption entries on assigned company's wallet (append-only) | Yes | STATED | Docket p.2 (Sec 2); Phase 1 G2 | Credit consumption for outreach/downloads. |
| ROL-07 | MOD-09 / FEA-25 | View, Create | Database | Own/assigned company profile download history (append-only) | Yes | STATED | Docket p.3 (Sec 4); Phase 1 G2 | Credit-deducted download tracking. |
| ROL-08 | MOD-03 / FEA-07 | View | Database | Job requirements marked open to consultants only | No | STATED | Docket p.2 (Sec 3), p.9 (B46); Phase 1 G2 | Enforced in DB/access layer. |
| ROL-08 | MOD-08 / FEA-21 | View, Create | Database | Own sourcing requests on consultant-open job requirements | Yes | STATED | Docket p.2 (Sec 2–3); Phase 1 G2 | Request to source. |
| ROL-08 | MOD-08 / FEA-22 | View, Create | Database | Consultant-open job requirements only; excludes blocking candidates | Yes | STATED | Docket p.2 (Sec 2–3); Phase 1 G2 | Sourcing and bulk outreach. |
| ROL-09 | MOD-03 / FEA-08 | View | Database | NOT STATED | No | INFERRED | Docket p.2 (Sec 3); Phase 1 G2 | Exact TPO permissions NOT STATED (see GAP-02). |
| ROL-09 | MOD-03 / FEA-09 | View | Database | NOT STATED | No | INFERRED | Docket p.2 (Sec 3); Phase 1 G2 | Exact TPO permissions NOT STATED (see GAP-02). |
| ROL-10 | MOD-06 / FEA-15 | View, Create, Edit | Database | Own gig worker profile only | No | INFERRED | Docket p.2 (Sec 2), p.3 (Sec 4); Phase 1 G2 | Separate profile from ROL-05 (see GAP-01). |
| ROL-10 | MOD-06 / FEA-16 | View, Create | Database | Own gig applications (one-way bidding) | No | INFERRED | Docket p.2 (Sec 2); Phase 1 G2 | Non-overlapping assignment windows enforced (see GAP-01). |

### 4.3 Restrictions, Blocking and Escalations (G3)

| ID | Restricted actor / role | Prohibited action | Guard / blocking condition | Violation outcome | Escalation / audit owner | Status | Source | Note |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| RST-01 | ACT-07 / ROL-07 | View or act on job requirements not assigned to their own company | Active effective-dated recruiter-to-organisation mapping check in database/access layer | Zero rows returned / action rejected | NOT STATED | STATED | Docket p.2 (Sec 3), p.8 (B34); Phase 1 BR-08, FR-13 | Escalation/audit owner NOT STATED (see GAP-08). |
| RST-02 | ACT-08 / ROL-08 | Work on or access job requirements not marked open to consultants | `consultant_open` flag check on job requirement in database/access layer | Access denied / action rejected by database | NOT STATED | STATED | Docket p.2 (Sec 3), p.9 (B46); Phase 1 BR-09, FR-21 | Escalation/audit owner NOT STATED (see GAP-08). |
| RST-03 | ACT-06 / ROL-06, ACT-07 / ROL-07, ACT-08 / ROL-08 | View a candidate who has blocked that employer, recruiter, or consultant | Blocking entry check (`ENT-08`) in database/access layer | Zero rows returned for the blocking candidate | NOT STATED | CONFLICTING | Docket p.2 (Sec 2–3), p.3 (Sec 4 Tier 2), p.10 (B59); Phase 1 BR-10, FR-12 | Mandatory rule on p.2 vs Tier 2 expected (omission justifiable) on p.3 (see GAP-09); owner NOT STATED (see GAP-08). |
| RST-04 | ACT-07 / ROL-07 | Register a candidate on a candidate's behalf (proxy registration) | Registration privilege excluded from Recruiter role; recruiters may only contact candidates | Action prohibited / rejected | NOT STATED | STATED | Docket p.2 (Sec 3); Phase 1 BR-11 | Escalation/audit owner NOT STATED (see GAP-08). |
| RST-05 | ROL-01 to ROL-10 | Update or delete append-only audit trail records | Append-only privilege restriction on audit trail table | UPDATE/DELETE rejected (zero privileges for application users) | NOT STATED | STATED | Docket p.2 (Sec 3), p.4 (Sec 5 RG4); Phase 1 BR-12, FR-11 | Escalation/audit owner NOT STATED (see GAP-08). |
| RST-06 | ROL-01 to ROL-10 | Hold more active sessions than `max_devices_per_user` allowed by licence | Transactional/DB check counting active sessions (excluding expired/revoked) against licence limit at login | Login attempt blocked and recorded in audit trail | NOT STATED | STATED | Docket p.4 (Sec 5 RG2, RG9); Phase 1 BR-14, BR-15, FR-20 | Escalation/audit owner NOT STATED (see GAP-08). |
| RST-07 | ACT-06 / ROL-06 | Assign separate sub-roles inside an employer organisation (e.g., posting, interviewing, pipeline) | Explicit v1 scope exclusion rule | Sub-roles excluded from schema; extension plan documented | NOT STATED | STATED | Docket p.2 (Sec 3); Phase 1 BR-21, BR-48 | Escalation/audit owner NOT STATED (see GAP-08). |
| RST-08 | ROL-01 to ROL-10 | Update or delete payment or wallet ledger entries | Append-only ledger constraint/privilege restriction | UPDATE/DELETE rejected; corrections posted as new entry referencing original | NOT STATED | STATED | Docket p.4 (Sec 5 RG10); Phase 1 BR-16, FR-24 | Escalation/audit owner NOT STATED (see GAP-08). |
| RST-09 | ROL-01 to ROL-10 | Update or delete profile download history or profile view history records | Append-only history rule | UPDATE/DELETE rejected | NOT STATED | STATED | Docket p.4 (Sec 5 RG10); Phase 1 BR-18, FR-25 | Escalation/audit owner NOT STATED (see GAP-08). |
| RST-10 | ACT-20 / ROL-10 | Hold overlapping gig assignment windows | Database constraint rejecting overlapping assignment windows for the same gig worker | Overlapping assignment rejected by database | NOT STATED | STATED | Docket p.8 (B35); Phase 1 BR-06, FR-16 | Escalation/audit owner NOT STATED (see GAP-08). |
| RST-11 | ACT-06 / ROL-06, ACT-20 / ROL-10 | Place two-way bids on gig requests | One-way bidding rule: gig workers apply; requester accepts or rejects | Reverse/counter-bids disallowed | NOT STATED | STATED | Docket p.2 (Sec 2); Phase 1 BR-02, FR-16 | Escalation/audit owner NOT STATED (see GAP-08). |
| RST-12 | ACT-06 / ROL-06, ACT-03 / ROL-03 | Create overlapping subscription periods for the same licence | Database constraint or exclusion rule where engine supports it | Overlapping subscription period rejected | NOT STATED | STATED | Docket p.4 (Sec 5 RG10); Phase 1 BR-17, FR-23 | Escalation/audit owner NOT STATED (see GAP-08). |
| RST-13 | ROL-01 to ROL-10 | Enforce privileges only in the UI | Mandatory enforcement in database or access layer | Violates mandatory security rule | NOT STATED | STATED | Docket p.2 (Sec 3); Phase 1 BR-07, BR-49 | Escalation/audit owner NOT STATED (see GAP-08). |

## 5. Links

| Actor | Stakeholder | Roles held | Edge profile | Restrictions applying |
| --- | --- | --- | --- | --- |
| ACT-01 | STK-07 | ROL-01 | NONE | RST-05, RST-06, RST-08, RST-09, RST-13 |
| ACT-02 | STK-07 | ROL-02 | NONE | RST-05, RST-06, RST-08, RST-09, RST-13 |
| ACT-03 | STK-07 | ROL-03 | NONE | RST-05, RST-06, RST-08, RST-09, RST-12, RST-13 |
| ACT-04 | NONE | ROL-04 | NONE | RST-05, RST-08, RST-09, RST-13 |
| ACT-05 | STK-02 | ROL-05 | NONE | RST-05, RST-06, RST-08, RST-09, RST-13 |
| ACT-06 | STK-03 | ROL-06 | NONE | RST-03, RST-05, RST-06, RST-07, RST-08, RST-09, RST-11, RST-12, RST-13 |
| ACT-07 | STK-04 | ROL-07 | NONE | RST-01, RST-03, RST-04, RST-05, RST-06, RST-08, RST-09, RST-13 |
| ACT-08 | STK-05 | ROL-08 | NONE | RST-02, RST-03, RST-05, RST-06, RST-08, RST-09, RST-13 |
| ACT-09 | STK-06 | ROL-09 | NONE | RST-05, RST-06, RST-08, RST-09, RST-13 |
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
| ACT-20 | STK-08 | ROL-10 | NONE | RST-05, RST-06, RST-08, RST-09, RST-10, RST-11, RST-13 |

## 6. Gaps to close

| ID | What is missing or conflicting | Where | Question to ask | Owner | Due |
| --- | --- | --- | --- | --- | --- |
| GAP-01 | INFERRED / missing — Gig worker omitted from Docket Sec 1 stakeholders and Sec 3 actors list; separate RBAC role inferred | STK-08, ACT-20, ROL-10 | Should Gig worker be formally listed as a stakeholder, actor, and distinct RBAC role separate from Candidate? | NOT STATED | NOT STATED |
| GAP-02 | NOT STATED — Goals, core tasks, and exact permissions for Super Admin, Admin, Account Admin, Guest, and Placement Officer (TPO) | ACT-01–04, ACT-09, ROL-01–04, ROL-09, G2 | What are the exact responsibilities, scope (e.g., TPO campus scoping), and CRUD/Approve permissions for these roles? | NOT STATED | NOT STATED |
| GAP-03 | NOT STATED — No Auditor, Support, or Regulator actor/edge profile named in source documents | Table 3.3 (Edge & System Actors) | Are dedicated Auditor, Support agent, or external Regulator actors required for audit reviews, support ticket resolution, or regulatory compliance? | NOT STATED | NOT STATED |
| GAP-04 | NOT STATED — Formal stakeholder influence ratings (High/Medium/Low) are not explicitly stated in the docket | STK-01 to STK-08 (Influence) | Confirm the formal influence rating for each Talentra stakeholder group. | NOT STATED | NOT STATED |
| GAP-05 | NOT STATED — Review and communication needs missing for STK-02 through STK-08 | STK-02 to STK-08 (Review / comm. need) | What review or communication cadence is required for each stakeholder group beyond Northbridge's panel defence? | NOT STATED | NOT STATED |
| GAP-06 | NOT STATED — Usage frequency for all 20 actors and schedule cadence for retention scheduler | ACT-01 to ACT-20 (Frequency of use), EDG-10 | What expected usage frequency applies to each person/system actor, and how often should the data retention scheduler run? | NOT STATED | NOT STATED |
| GAP-07 | NOT STATED — External boundary failure/outage impact, data ownership, idempotency, and audit rules | EDG-01 to EDG-09 (Failure / outage impact) | What is the required failure/outage behaviour, source of truth, idempotency strategy, and audit mechanism for each of the 9 external boundaries? | NOT STATED | NOT STATED |
| GAP-08 | NOT STATED — Escalation and audit owners for all 13 restriction rules | RST-01 to RST-13 (Escalation / audit owner) | Which role or team owns audit review and escalation when any restriction or blocking rule is triggered or violated? | NOT STATED | NOT STATED |
| GAP-09 | CONFLICTING — Candidate blocking lists classified as mandatory core workflow/rule on Docket p.2 vs Tier 2 expected (omission justifiable) on p.3 | RST-03, G2 (ROL-05 / FEA-12) | Are blocking lists mandatory (Tier 1/core rule) or optional with justification (Tier 2)? | NOT STATED | NOT STATED |
| GAP-10 | NOT STATED — Sign-in methods beyond password hashing (OTP, SSO, MFA) | ROL-01 to ROL-10 (Auth / session constraint) | Are OTP, SSO, or MFA required for any roles, especially administrators? | NOT STATED | NOT STATED |
| GAP-11 | NOT STATED — Numeric licence limits (`max_users` and `max_devices_per_user`) per subscription plan | ROL-01–03, ROL-05–10 (Licence / device limit rule) | What numeric maximum users per licence and maximum devices per user apply to each plan? | NOT STATED | NOT STATED |
| GAP-12 | NOT STATED — Applicable laws and standards (e.g., DPDP, GDPR, PCI) affecting regulatory actors and consent/privacy | Table 3.3, ROL-01–10 | Which privacy, employment, or financial laws/standards apply to Talentra? | NOT STATED | NOT STATED |
| GAP-13 | NOT STATED — Numeric data retention durations (months/years) for candidate deletion on request and inactivity | ACT-19, EDG-10 | What numeric retention periods apply per entity before archival or deletion? | NOT STATED | NOT STATED |
| GAP-14 | NOT STATED — Maximum notification message body length allowed for audit storage | ACT-15, EDG-06 | What maximum message body length (characters/bytes) may be stored for notification delivery audit? | NOT STATED | NOT STATED |
| GAP-15 | NOT STATED — Stakeholder/parent hierarchy between Super Admin, Admin, and Account Admin | ROL-01, ROL-02, ROL-03 (Parent / inherits) | Does Admin inherit from Super Admin or hold a distinct subset of privileges, and does Account Admin inherit from Employer? | NOT STATED | NOT STATED |
| GAP-16 | NOT STATED — Docket version number and publication date missing | Section 1 (Document details) | What is the official version number and publication date of Talentra-Database-Design-Hackathon-Docket.pdf? | NOT STATED | NOT STATED |

## 7. Text left out

| Source | What it covers | Why it was left out |
| --- | --- | --- |
| Docket p.1, p.6–11 | Hackathon team size (3–5), Member A/B/C module ownership assignments, and delivery schedule (B1–B82) | Project delivery roles, not Talentra product stakeholders, personas, or RBAC roles. |
| Docket p.2 (Scope), p.5 (Env), p.12 | Out-of-scope UI/ETL notes, participant laptop specs, synthetic data generator, panel defence evaluation instructions, closing message | Hackathon administration and evaluation logistics, not actor/role definitions. |
| Docket p.3 (Sec 4 Tier 3) | Optional stretch coverage (salary benchmarks, company ratings, trending job snapshots, dashboard aggregates, feature flags) | Explicitly optional and unassigned to any module or actor. |
| Docket p.4 (Sec 5 RG1, RG5, RG8) | SQL naming conventions, nullability rules, and physical object naming rules | Physical database design standards outside stakeholder, persona, and RBAC modelling. |
| Phase 1 Sections 3.3–3.5, 4 | Detailed workflows, functional requirements, entity attributes/relationships, and non-functional targets not directly defining actors, roles, permissions, or restrictions | Covered in upstream Phase 1 Requirement Analysis Docket v1.2; referenced only where they constrain roles/actors. |

## 8. Words and short forms

| Term | Meaning in this project |
| --- | --- |
| OSG | Output Schema Graph, the structured template used for Phase 2 (Stakeholders, Personas and Roles). |
| RBAC | Role-based access control, enforced in the database or access layer rather than only in the UI. |
| TPO | Placement Officer (Training and Placement Officer), an actor listed in Docket Sec 3. |
| RG | Rule group in Docket Section 5 (Data Standards and Domain Rules). |
| STK | Stakeholder ID prefix (`STK-01` to `STK-08`). |
| ACT | Actor/Persona ID prefix (`ACT-01` to `ACT-20`). |
| EDG | Edge and System Actor Profile ID prefix (`EDG-01` to `EDG-10`). |
| ROL | Role ID prefix (`ROL-01` to `ROL-10`). |
| RST | Restriction, Blocking and Escalation rule ID prefix (`RST-01` to `RST-13`). |
| GAP | Open gap or conflict ID prefix (`GAP-01` to `GAP-16`). |
| MOD / FEA | Module and Feature IDs traced from upstream Phase 1 Requirement Analysis Docket v1.2. |
| Effective-dated | Record tracking validity across time via start/end dates, required for recruiter-to-organisation mapping (Docket p.8 B34). |
| Append-only | Record storage permitting inserts only, prohibiting UPDATE or DELETE by application users (audit trail, payment/wallet ledgers, view/download history). |
| One-way bidding | Gig marketplace rule where gig workers apply to gig requests and requesters accept or reject; bids do not flow in both directions. |
| Tokenisation | Replacing raw sensitive values (e.g., national identity numbers) with a non-sensitive token. |
| UTF-8 | Character encoding required end to end for all stored text. |
| OTP / SSO / MFA | One-time password / single sign-on / multi-factor authentication methods noted as NOT STATED beyond password hashing. |
| DPDP / GDPR / PCI | Example privacy/financial regulations cited as unstated in GAP-12. |

## 9. Version history

| Version | Date | What changed | Items added, changed or removed | Reason | Changed by |
| --- | --- | --- | --- | --- | --- |
| 1.0 | 2026-12-31 | First version | 61 core items added (8 STK, 20 ACT [10 Person, 9 External system, 1 Scheduled job], 10 EDG, 10 ROL, 13 RST: 46 STATED, 14 INFERRED, 1 CONFLICTING); 53 G2 Role-Permission rows; 20 Link rows; 16 GAP rows | Initial isolated Phase 2 OSG fill (`phase2_trial_2`) from Talentra Hackathon Docket PDF and Phase 1 Requirement Analysis Docket v1.2 | Gemini Helium (Medium), phase2_trial_2 |