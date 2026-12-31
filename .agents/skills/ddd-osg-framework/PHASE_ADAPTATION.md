# Adapting the OSG Package Across All 8 DDD Stages & 46 Steps

For every phase below, keep the **same 7-artifact workflow**, **same 6 OSG Scorecard parameters**, **same 8 Output Scorecard parameters**, **same `documents/` + `final outputs/` folder layout**, and **Sections 1, 2, 5, 6, 7, 8, 9** — swap only **Sections 3 & 4** (the two content groups, their parameters, and cross-table links `R1–Rn`) plus the **phase-specific research inputs**.

## Stage 1 · Discover (Exit Gate G1: Problem understood)
| Step | Phase Folder | Source Inputs | Group A (What) & Group B (Quality/Rules) | Key Validation Focus |
| :-: | :--- | :--- | :--- | :--- |
| 01 | `01 Requirement Analysis Docket` | Raw brief / docket PDF | **F1–F5** Modules, Actors, Workflows, Business rules, Entities · **N1–N5** Scalability, Compliance, Security, UX, Multi-tenancy | Baseline OSG package (already built in `Requirement analysis OSG package/`). Check `R1–R12`. |
| 02 | `02 Stakeholders Personas and Roles` | Step 01 frozen output | **A** Stakeholders, Personas, Actors (Person/System/Job) · **B** Roles, Permissions, Scope restrictions, Escalations | Every `REQ-`/feature maps to ≥ 1 actor; include edge actors (auditors, support, batch jobs). |
| 03 | `03 Feature Discovery` | Step 01–02 + ≥ 3 competitors | **A** Feature inventory (Must/Should/Differentiator), User journeys · **B** Competitor coverage matrix (match/exceed/gap) | Every feature traces to `REQ-` or flagged as new insight; external sources cited. |
| 04 | `04 NFR Discovery` | Step 01–03 + regulations | **A** Performance, Scale, Availability, Reliability · **B** Security, Privacy, Compliance, Accessibility, RTO/RPO | **Every** NFR has a numeric target, unit, and test method. |
| 05 | `05 Business Workflow Analysis` | Step 01–04 | **A** Core workflows, Triggers, Steps, Decisions, End states · **B** Exception catalogue (cancel, refund, retry, timeout) | 100% of Must-have features appear in ≥ 1 workflow; non-happy paths included. |

## Stage 2 · Model (Exit Gate G2: Model defined)
| Step | Phase Folder | Source Inputs | Group A & Group B | Key Validation Focus |
| :-: | :--- | :--- | :--- | :--- |
| 06 | `06 Entities Discovery` | Step 01–05 | **A** Core/transaction entities (`ENT-`) · **B** Reference, history, audit, config entities | Every workflow step reads/writes ≥ 1 entity; synonyms merged. |
| 07 | `07 Attributes Discovery` | Step 06 | **A** Stored attributes (type, length, unit, mandatory, example) · **B** Derived/multi-valued attributes & domain standards | Zero attributes missing type or example; no sentinel values. |
| 08 | `08 Entity Lifecycle and State Machines` | Step 05–06 | **A** States & allowed transitions (trigger, actor, guard) · **B** Illegal transitions (negative test cases) | Every state has entry & exit or is marked terminal. |
| 09 | `09 Database Tables and Relationships Discovery` | Step 06–08 | **A** 3NF tables, PK/FK keys, junctions · **B** Cardinality, optionality, history strategy (SCD/audit/snapshot) | Both-direction cardinality stated; denormalisation justified. |
| 10 | `10 Data Dictionary v1` | Step 07–09 | **A** Technical metadata (table, col, type, constraint, default) · **B** Business metadata (plain name, definition, example, owner) | Newcomer can write a correct SQL query using only the dictionary. |
| 11 | `11 Data Rules and Constraints Discovery` | Step 05, 07–10 | **A** Single-table rules (PK, UK, NOT NULL, CHECK, format) · **B** Cross-table rules & enforcement layer (DB/app/pipeline) | Every rule has `BR-` ID and explicit enforcement point. |
| 12 | `12 Data Classification and Privacy` | Step 04, 10–11 | **A** Column sensitivity (`Public`/`Internal`/`Personal`/`Sensitive`) · **B** Masking, encryption, tokenisation, consent, retention, erasure | 100% of personal/sensitive columns have protection & retention period. |

## Stage 3 · Prove (Exit Gate G3: Model proven)
| Step | Phase Folder | Core OSG Adaptation (What → Proof) | Key Validation Focus |
| :-: | :--- | :--- | :--- |
| 13 | `13 Data Volumetrics and Distribution Profile` | Launch/1yr/3yr row counts, growth · Skew, cardinality, null rates, peak bursts | Every table has reasoned assumptions (no uniform random guesses). |
| 14 | `14 Sample Data Generation (Discovery)` | Generator spec & seed rules · Edge cases, invalid rows & golden dataset | Covers every state, relationship, duplicate & boundary. |
| 15 | `15 Test Suite v1 - Data` | Positive integrity tests · Negative rejection tests (keys, orphans, ranges) | Every rule has ≥ 1 positive and ≥ 1 negative test. |
| 16 | `16 Schema Coverage against Business Workflow` | Workflow step × table matrix · SQL proof queries & gap list | 100% step coverage or logged gap with owner. |
| 17 | `17 Design-Based Refinement` | Model diffs (add/split/merge/drop) · Design trade-offs & re-test results | All gaps closed or deferred with written reason; Suite v1 re-run. |
| 18 | `18 Business Rules and Data Constraints v2` | Policies, limits, eligibility, approvals · Decision tables & enforcement layer | Every `BR-` has ID, owner, enforcement point, planned test. |
| 19 | `19 Data Dictionary v2` | Live DB catalog export · Rule IDs, classification, volumetrics | Script confirms zero drift between DB and dictionary. |
| 20 | `20 Test Suite v2 - Data Business and NFR` | Business rule & transition tests · Boundary & volume NFR tests | Every rule, transition & NFR linked to ≥ 1 test ID. |
| 21 | `21 Baseline ER and Physical Model` | Physical ER, indexes, partitions · DDL scripts & migration v1 | DDL runs cleanly on empty DB and Suite v2 passes. |

## Stage 4 · Platform (Exit Gate G4: Data platform ready)
| Step | Phase Folder | Core OSG Adaptation | Key Validation Focus |
| :-: | :--- | :--- | :--- |
| 22 | `22 Integration and Source Mapping` | External boundaries, ownership, contracts · Field mapping, failure/idempotency/audit | Every inbound/outbound field mapped with sync direction & conflict rule. |
| 23 | `23 Data Generation at Scale` | Laptop/full-scale distributions · Performance extrapolation model | Volumes match Step 13 profile within tolerance; first degrading query named. |
| 24 | `24 Data Seeding` | Idempotent seed scripts per env · Reference/master/demo datasets | Running seed twice yields identical DB state. |
| 25 | `25 Data Ingestion` | VTL pipeline & error handling · Quarantine reason codes & reconciliation | `Source = Loaded + Quarantined` verified. |
| 26 | `26 Test Automation - Data Quality and Analytics` | Automated DQ checks (6 dimensions) · Table DQ scores & CI trigger | Single-command execution in CI. |
| 27 | `27 Test Automation - Business Rules` | Automated rule & state tests · Decision-table test mapping | Every `BR-` has a passing automated test. |
| 28 | `28 Test Automation - NFR` | Latency (`p50/p95/p99`), concurrency, RTO/RPO · Security/access abuse scans | Every Step 04 target measured & met or gap-logged. |

## Stage 5 · Insight (Exit Gate G5: Insight validated)
| Step | Phase Folder | Core OSG Adaptation | Key Validation Focus |
| :-: | :--- | :--- | :--- |
| 29 | `29 KPI Discovery` | KPI definitions (formula, grain, tables) · Leading/lagging, owner, refresh, targets | Every KPI computable from schema (else loop back to Stage 3). |
| 30 | `30 Business Intelligence and Analytics (C-Suite)` | Star schema/marts & dashboards · Reconciliation queries & insight narrative | Every dashboard metric reconciles 100% to source tables. |

## Stage 6 · Specify (Exit Gate G6: Specification signed off)
| Step | Phase Folder | Core OSG Adaptation |
| :-: | :--- | :--- |
| 31 | `31 Feature Analysis and Requirements Engineering` | Prioritised stories (MoSCoW/RICE) · Given/When/Then acceptance criteria |
| 32 | `32 PRD - Product Requirements Document` | Vision, personas, features, NFRs, KPIs · Explicit "Not Doing" scope guard |
| 33 | `33 Requirements vs Database Gap Analysis` | Story × table/column mapping · Unsupported stories & unused tables + KPI impact |
| 34 | `34 Traceability Matrix` | `REQ-` ↔ `FEAT-/US-` ↔ `ENT-` ↔ `BR-` ↔ `TC-` ↔ `KPI-` (script-generated) |
| 35 | `35 UAT Scenarios Test Suite Discovery` | Persona-based UAT happy + exception paths · Golden-dataset expected outcomes |

## Stage 7 · Design (Exit Gate G7: Design approved)
| Step | Phase Folder | Core OSG Adaptation |
| :-: | :--- | :--- |
| 36 | `36 Prototyping` | Key journeys with realistic/edge data · Persona feedback log by story ID |
| 37 | `37 Architecture Definition` | ADRs (choice, rejected options, trade-offs) · NFR → ADR mapping |
| 38 | `38 HLD - High-Level Design` | Components, flows, interfaces · Failure paths (retry, timeout, fallback) |
| 39 | `39 LLD - Low-Level Design` | Module specs, OpenAPI contracts, errors · Idempotency, pagination, rule IDs |
| 40 | `40 Test Suite - Functional` | Equivalence/boundary/negative cases · Story/AC linkage |
| 41 | `41 Test Suite - Integration End-to-End and Security` | Contract, E2E & OWASP/RBAC abuse tests · Workflow/interface linkage |

## Stage 8 · Release (Exit Gate G8: Release ready)
| Step | Phase Folder | Core OSG Adaptation |
| :-: | :--- | :--- |
| 42 | `42 Code Generation` | Story-linked implementation generated from verified LLD/DDL/tests |
| 43 | `43 AI Output Review and Code Verification` | Drift vs dictionary/rules/LLD · Static, dependency & secret scans |
| 44 | `44 Test Execution and Defect Loop` | Full suite run results · Defect severity log & root-cause step trace |
| 45 | `45 Release` | CI/CD, migration plan, go/no-go checklist · Rehearsed rollback |
| 46 | `46 Observe and Learn` | Live KPIs vs targets, incident log · Retrospective feeding next Stage 1 |
