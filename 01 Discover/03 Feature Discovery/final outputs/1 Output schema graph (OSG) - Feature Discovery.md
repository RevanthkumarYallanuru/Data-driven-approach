# Output Schema Graph (OSG) — Phase 1 · Step 3: Feature Discovery

**Project:** Talentra (Northbridge Workforce Systems)  
**Lifecycle Position:** Phase 1 (`01 Discover`) · Step 3 (`03 Feature Discovery`)  
**Master Reference OSG:** `1 Output schema graph (OSG) - final.docx` (Mentor reference, Dec 29, 2026 — structure unchanged)  
**Companion Scorecards:** `2 OSG scorecard - final.xlsx` · `6 Output document scorecard - final.xlsx`  
**Filled Deliverable:** `5 Feature Discovery - Talentra v1.0.docx`  
**Date:** 2026-12-31

---

## 1. Purpose & Traceability Boundary

| Item | Specification |
| :--- | :--- |
| **Step goal** | Discover, inventory, prioritise (MoSCoW), and trace every user-facing feature, workflow, rule, and data domain in Talentra, benchmarked against **Naukri**, **Monster**, and **LinkedIn** (Docket Sec 4). |
| **Authorized inputs** | 1. `resurces/Talentra-Database-Design-Hackathon-Docket.pdf` (primary truth)<br>2. `documents/competitor_research_notes.md` (cited Naukri, Monster, LinkedIn research)<br>3. Upstream frozen outputs: Step 1 `Requirement Analysis Docket v1.3`, Step 2 `Stakeholders Personas and Roles v1.2` |
| **Downstream consumers** | Step 4 (`04 NFR Discovery`), Step 5 (`05 Business Workflow Analysis`), Phase 2 (`02 Model`: Steps 6–12) |
| **Mentor constraint** | The 10-parameter, 60-sub-parameter OSG structure (`F1–F5`, `N1–N5`, 26 tables, `Q1–Q23`) and both Excel scorecards remain **unchanged**. Step-specific prompts (`3`, `4`, `7`) guide Feature Discovery depth inside these exact tables. |

---

## 2. Visual Output Schema Graph (Mermaid)

```mermaid
flowchart TD
    SRC["Authorized Sources: Docket PDF + Competitor Research Notes + Upstream Steps 1-2"] --> OSG["Step 3 Feature Discovery OSG (9 Sections · 10 Parameters · 60 Sub-parameters)"]

    subgraph GA["Group A: Functional Requirements (Section 3 · F1 to F5)"]
        F1["F1: Modules & Features (F1.1-F1.6)<br/>MOD · SUB · FEA · FR + MoSCoW + Acceptance Criteria<br/>+ Competitor parity notes in Note"]
        F2["F2: Roles & Actors (F2.1-F2.6)<br/>STK · ACT (Person/Ext/Job) · ROL · Permissions"]
        F3["F3: Workflows (F3.1-F3.6)<br/>WF Triggers · Ordered Steps · Decisions · Exceptions · End States"]
        F4["F4: Business Requirements & Rules (F4.1-F4.6)<br/>BRQ + Success Measures · BR Condition/Outcome/Exception"]
        F5["F5: Data Entities (F5.1-F5.6)<br/>ENT Attributes · Stages · Relationships · Source · Sensitivity"]
    end

    subgraph GB["Group B: Non-Functional Requirements (Section 4 · N1 to N5)"]
        N1["N1: Scalability (N1.1-N1.6)<br/>10M profiles · 1M jobs · 100M apps"]
        N2["N2: Compliance (N2.1-N2.6)<br/>Consent · Retention · Audit Evidence"]
        N3["N3: Security (N3.1-N3.6)<br/>Auth · Encryption · Audit Log · Threats"]
        N4["N4: User Experience (N4.1-N4.6)<br/>UTF-8 · Keyed Multilingual UI · Fallback"]
        N5["N5: Multi-Tenancy (N5.1-N5.6)<br/>Company Isolation · Licences · Device Caps"]
    end

    subgraph GOV["Traceability & Governance (Sections 1, 2, 5 to 9)"]
        S2["Sec 2: Quantitative Counts (Q1-Q23)<br/>Sum Checks: T1 · T2 · T3"]
        S5["Sec 5: Cross-Table Links<br/>FEA -> MOD / ROL / WF / BRQ / BR / ENT / NFR"]
        S6["Sec 6: Gaps to Close (GAP-xx)<br/>NOT STATED · CONFLICTING · Competitor Gaps"]
        S79["Sec 7 Text Left Out · Sec 8 Glossary · Sec 9 Version History"]
    end

    OSG --> GA
    OSG --> GB
    OSG --> GOV

    F1 -->|"R1 FEA to ROL"| F2
    F1 -->|"R2 FEA to WF"| F3
    F1 -->|"R3 FEA to BRQ/BR"| F4
    F1 -->|"R4 FEA to ENT"| F5
    F1 -->|"R5 Feature NFRs"| GB
    GA --> S5
    GB --> S5
    GA --> S6
    GB --> S6
    S5 --> S2
```

---

## 3. Parameter & Feature Discovery Mapping (10 Parameters · 60 Sub-parameters)

| Code | Parameter | Tables in Output | Step 3 Feature Discovery Focus |
| :-: | :--- | :--- | :--- |
| **F1** | Modules and features (`F1.1–F1.6`) | Modules/Sub-modules (`MOD`, `SUB`), Features (`FEA`), Functional Requirements (`FR`) | Full feature catalogue (`29 FEA`, `35 FR`) across `11` modules, MoSCoW priority (`Must`/`Should`/`Could`/`Won't`), testable acceptance criteria, and Naukri/Monster/LinkedIn parity annotations in `Note`. |
| **F2** | Roles and actors (`F2.1–F2.6`) | Stakeholders (`STK`), Actors (`ACT`), Roles (`ROL`), Permissions | Maps every feature to its human actors (`Candidate`, `Gig worker`, `Employer`, `Recruiter`, `Consultant`, `TPO`, `Admins`, `Guest`), external systems (`ACT-10..18`), and CRUD/Approve permissions. |
| **F3** | Workflows (`F3.1–F3.6`) | Workflows (`WF`), Steps (`WF-xx.y`) | Maps all core user journeys (`WF-01..11`) from trigger to end state, linking each step to its actor, feature, decision branch, and exception. |
| **F4** | Business requirements & rules (`F4.1–F4.6`) | Business requirements (`BRQ`), Business rules (`BR`) | Captures business drivers (legacy consolidation, gig revenue primacy, competitor coverage) and governing rules (recruiter own-company scope, consultant-open gate, candidate blocking, one-way gig bidding, RG1–RG10). |
| **F5** | Data entities (`F5.1–F5.6`) | Entities (`ENT`), Relationships | Captures all `50` domain entities, key attributes, lifecycle stages, data sources, RG6 sensitivity tags, and cross-entity relationships powering each feature. |
| **N1** | Scalability (`N1.1–N1.6`) | Scalability (`NFR-SCL`) | Target full-scale (`10M` profiles / `1M` jobs / `100M` apps) and laptop seed (`1M` / `100k` / `5M`); marks missing latency/concurrency targets `NOT STATED`. |
| **N2** | Compliance (`N2.1–N2.6`) | Compliance (`NFR-CMP`), Laws & standards | Consent tracking, data retention/deletion rules, audit evidence; flags unstated external laws as `NOT STATED`. |
| **N3** | Security (`N3.1–N3.6`) | Security (`NFR-SEC`) | DB/access-layer RBAC, password hashing, tokenised ID verification (no raw national IDs), no stored card/bank numbers, append-only audit trail. |
| **N4** | User experience (`N4.1–N4.6`) | User experience (`NFR-UX`) | End-to-end UTF-8, keyed multilingual UI translation table with default-language fallback; marks out-of-scope UI checks `NOT APPLICABLE`. |
| **N5** | Multi-tenancy (`N5.1–N5.6`) | Multi-tenancy (`NFR-MT`) | Company-level tenant isolation, effective-dated recruiter scoping, positive-integer licence user/device limits, concurrent login session enforcement. |

---

## 4. Competitor Benchmark Mapping (Naukri · Monster · LinkedIn)

Competitor findings from `documents/competitor_research_notes.md` (retrieved `2026-12-31`) are anchored inside `F1` (`FEA` Notes) and `Section 6` (`GAP-55..GAP-60`) without inventing Docket requirements:

- **Where Talentra exceeds all 3 competitors:** Integrated gig marketplace (separate profile, one-way bidding, non-overlapping windows, external fulfilment handoff/earnings, blacklists, ratings), native consultant marketplace, enterprise licence/seat/device governance, append-only financial/audit/download ledgers, candidate-controlled DB-enforced blocking, and multilingual keyed UI data.
- **Competitor coverage gaps logged in Section 6:** Peer endorsements & recommendations (`GAP-55`, LinkedIn), structured IT skill versions/years/last-used (`GAP-56`, Naukri), expected salary & notice period preferences (`GAP-57`, Naukri/Monster), company culture/Life tab (`GAP-58`, LinkedIn), confidential/anonymous resume mode (`GAP-59`, Monster), and veteran/diversity filters (`GAP-60`, Monster).

---

## 5. Filling Rules & Quality Gates

1. **Single source of truth:** Derive all `STATED` rows strictly from the Talentra Docket PDF. Mark competitor/derived notes `INFERRED` with reason, internal Docket clashes `CONFLICTING` (keeping both sides + Section 6 `GAP` row), and missing values `NOT STATED` (+ `GAP` row).
2. **Exact structure & IDs:** Keep all 9 sections, all 26 tables, and all columns in the exact mentor OSG order. Never reuse an ID; zero leftover `[brackets]`; zero placeholder words (`dummy`, `demo`).
3. **Section 2 counts (`Q1–Q23`):** Fill last by counting finished tables. Must satisfy `T1` (`Q19 = sum(Q1..Q12)`), `T2` (`Q19 = Q20 + Q21 + Q22`), and `T3` (`Q12 = sum(Q13..Q17)`).
4. **Independence & Excel verification:**
   - Run Prompt 1, Trials 1–3, Prompt 2 Final, and Prompt 3 in fresh isolated sessions.
   - Run Prompt 3 on a **different model** from Prompt 2.
   - Never modify scorecard formulas, weights, or targets; recalculate via Microsoft Excel COM (`CalculateFullRebuild()`).
   - Write scorecard `Result` metadata strictly to **`C7:C10`** (`C7` = short version `1.01`/`1.02`/`1.03`, `C8` = `Y. Revanth Kumar`, `C9` = `YYYY-MM-DD`, `C10` = actual integer run count); never overwrite `B7:B10` labels.
   - Leave `People` checks empty (`NEEDS PEOPLE`) and `Reviewed by` as `NOT REVIEWED` until human sign-off.
