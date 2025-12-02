# EMA Drug Approval Process & Database Integration Flowchart

## Overview
This flowchart visualizes the European Medicines Agency (EMA) drug approval process and shows how various EMA databases capture data at each stage of the pharmaceutical lifecycle.

---

## Drug Approval Process Flowchart

```mermaid
flowchart TD
    Start([Drug Discovery & Development]) --> PreClinical[Pre-Clinical Research]

    PreClinical --> ScientificAdvice{Scientific Advice<br/>Requested?}
    ScientificAdvice -->|Yes| ScientificAdviceDB[(Scientific Advice<br/>Registry)]
    ScientificAdvice -->|No| OrphanCheck
    ScientificAdviceDB --> OrphanCheck

    OrphanCheck{Orphan Drug<br/>Designation?}
    OrphanCheck -->|Yes| OrphanDB[(Orphan Drug<br/>Register)]
    OrphanCheck -->|No| PrimeCheck
    OrphanDB --> PrimeCheck

    PrimeCheck{PRIME Scheme<br/>Eligible?}
    PrimeCheck -->|Yes| PrimeDB[(PRIME<br/>Database)]
    PrimeCheck -->|No| ClinicalTrials
    PrimeDB --> ClinicalTrials

    ClinicalTrials[Clinical Trial Application]
    ClinicalTrials --> Phase1[Phase I Trials]

    Phase1 --> CTIS1[(CTIS/EudraCT<br/>Clinical Trials DB)]
    CTIS1 --> Phase2[Phase II Trials]

    Phase2 --> CTIS2[(CTIS/EudraCT<br/>Trial Data)]
    CTIS2 --> Phase3[Phase III Trials]

    Phase3 --> CTIS3[(CTIS/EudraCT<br/>Trial Results)]
    CTIS3 --> MASubmission[Marketing Authorization<br/>Application Submission]

    MASubmission --> ProcedureType{Authorization<br/>Procedure Type}

    ProcedureType -->|Centralized| CHMP[CHMP Review]
    ProcedureType -->|MRP/DCP| NCA[NCA Coordination]
    ProcedureType -->|National| NationalAuth[National Authority Review]

    CHMP --> CHMPOpinion{CHMP Opinion}
    NCA --> NCAAgreement{Member States<br/>Agreement}
    NationalAuth --> NationalDecision{National<br/>Decision}

    CHMPOpinion -->|Positive| ECDecision[European Commission<br/>Final Decision]
    CHMPOpinion -->|Negative| Refusal[Application Refused]

    NCAAgreement -->|Agreement| Approval
    NCAAgreement -->|Disagreement| CHMPReferral[CHMP Referral]
    CHMPReferral --> ECDecision

    NationalDecision -->|Approved| Approval
    NationalDecision -->|Refused| Refusal

    ECDecision --> Approval[Marketing Authorization<br/>Granted]

    Approval --> Article57[(Article 57 Database<br/>EU Medicines Register)]
    Article57 --> SPOR[(SPOR System<br/>SMS/OMS/PMS<br/>IDMP Data)]

    SPOR --> EPAR[(EPAR Published<br/>Assessment Report)]

    EPAR --> PostMarket[Post-Marketing Phase]

    PostMarket --> Safety[Pharmacovigilance]
    Safety --> EudraVigilance[(EudraVigilance<br/>ADR Reports)]

    PostMarket --> Variations[Variations &<br/>Updates]
    Variations --> Article57Update[(Article 57<br/>Updated)]

    PostMarket --> PSUR[Periodic Safety<br/>Update Reports]
    PSUR --> PRAC[PRAC Assessment]
    PRAC --> EudraVigilance

    PostMarket --> Renewal{5-Year<br/>Renewal}
    Renewal -->|Approved| Continued[Continued Authorization]
    Renewal -->|Refused| Withdrawal[Authorization Withdrawn]

    Continued --> Article57Update

    EudraVigilance --> SignalDetection{Safety Signals<br/>Detected?}
    SignalDetection -->|Yes| SafetyReferral[Safety Referral<br/>to PRAC/CHMP]
    SignalDetection -->|No| PostMarket

    SafetyReferral --> RegulatoryAction{Regulatory<br/>Action}
    RegulatoryAction -->|Update PI| Article57Update
    RegulatoryAction -->|Suspend/Revoke| Withdrawal
    RegulatoryAction -->|No Action| PostMarket

    Refusal --> EndRefused([Application Process Ends])
    Withdrawal --> EndWithdrawn([Authorization Withdrawn])

    style Start fill:#e1f5e1
    style Approval fill:#c8e6c9
    style Refusal fill:#ffcdd2
    style Withdrawal fill:#ffcdd2
    style EndRefused fill:#ffcdd2
    style EndWithdrawn fill:#ffcdd2

    style Article57 fill:#bbdefb
    style SPOR fill:#bbdefb
    style EPAR fill:#bbdefb
    style CTIS1 fill:#bbdefb
    style CTIS2 fill:#bbdefb
    style CTIS3 fill:#bbdefb
    style EudraVigilance fill:#bbdefb
    style OrphanDB fill:#bbdefb
    style PrimeDB fill:#bbdefb
    style ScientificAdviceDB fill:#bbdefb
    style Article57Update fill:#bbdefb
```

---

## EMA Database Architecture & Integration

```mermaid
flowchart TB
    subgraph Legal["LEVEL 1: LEGAL FRAMEWORK"]
        EU_Law[EU Legislation<br/>Regulation 726/2004<br/>CTR 536/2014<br/>ISO IDMP Standards]
    end

    subgraph Coordination["LEVEL 2: COORDINATION BODIES"]
        EC[European Commission<br/>DG SANTE]
        EDQM[European Directorate<br/>Quality Medicines<br/>Ph.Eur. Standards]
    end

    subgraph EMA_Core["LEVEL 3: EMA CENTRAL DATABASES"]
        subgraph Pipeline["PIPELINE DRUGS"]
            CTIS[(CTIS<br/>Clinical Trials<br/>Information System)]
            EudraCT[(EudraCT<br/>Legacy Clinical Trials)]
            Orphan[(Orphan Drug<br/>Register)]
            Prime[(PRIME<br/>Scheme Database)]
            ScientificAdv[(Scientific Advice<br/>Registry)]
        end

        subgraph Approved["APPROVED DRUGS"]
            Article57[(Article 57 Database<br/>EU Medicines Register)]
            SPOR_System[(SPOR System<br/>• SMS: Substances<br/>• OMS: Organizations<br/>• PMS: Products<br/>• RMS: Referentials)]
            EPAR[(EPAR<br/>Assessment Reports)]
            EudraVig[(EudraVigilance<br/>Safety Database)]
        end

        subgraph Committees["EMA COMMITTEES"]
            CHMP[CHMP<br/>Human Medicines]
            PRAC[PRAC<br/>Pharmacovigilance]
            COMP[COMP<br/>Orphan Medicines]
            CAT[CAT<br/>Advanced Therapies]
            PDCO[PDCO<br/>Paediatrics]
        end
    end

    subgraph Network["LEVEL 4-5: REGULATORY NETWORK"]
        HMA[HMA<br/>Heads of Medicines<br/>Agencies]
        NCAs[National Competent<br/>Authorities<br/>27 EU Member States]
    end

    subgraph National["LEVEL 6: NATIONAL DATABASES"]
        BfArM[Germany: BfArM<br/>PharmNet Bund]
        ANSM[France: ANSM<br/>Public Database]
        CIMA[Spain: AEMPS<br/>CIMA]
        AIFA[Italy: AIFA<br/>Farmaci DB]
        MHRA[UK: MHRA<br/>Products DB]
    end

    EU_Law --> EC
    EU_Law --> EDQM

    EC --> CHMP
    EDQM --> Article57

    Pipeline --> CHMP
    CHMP --> Approved

    CHMP <--> PRAC
    CHMP <--> COMP
    CHMP <--> CAT
    CHMP <--> PDCO

    Approved --> EudraVig
    PRAC --> EudraVig

    CHMP --> HMA
    HMA <--> NCAs

    NCAs --> National

    Article57 <--> NCAs
    EudraVig <--> NCAs
    CTIS <--> NCAs

    style EU_Law fill:#fff9c4
    style EC fill:#ffe0b2
    style EDQM fill:#ffe0b2

    style CTIS fill:#e1bee7
    style EudraCT fill:#e1bee7
    style Orphan fill:#e1bee7
    style Prime fill:#e1bee7
    style ScientificAdv fill:#e1bee7

    style Article57 fill:#81d4fa
    style SPOR_System fill:#81d4fa
    style EPAR fill:#81d4fa
    style EudraVig fill:#81d4fa

    style CHMP fill:#a5d6a7
    style PRAC fill:#a5d6a7
    style COMP fill:#a5d6a7
    style CAT fill:#a5d6a7
    style PDCO fill:#a5d6a7

    style HMA fill:#ffcc80
    style NCAs fill:#ffcc80

    style BfArM fill:#bcaaa4
    style ANSM fill:#bcaaa4
    style CIMA fill:#bcaaa4
    style AIFA fill:#bcaaa4
    style MHRA fill:#bcaaa4
```

---

## Database Data Flow by Drug Status

```mermaid
flowchart LR
    subgraph Development["DEVELOPMENT PHASE<br/>(Pipeline Drugs)"]
        direction TB
        D1[Research & Development]
        D2[Scientific Advice Registry]
        D3[Orphan/PRIME Designation]
        D4[Clinical Trials<br/>CTIS/EudraCT]

        D1 --> D2
        D2 --> D3
        D3 --> D4
    end

    subgraph Review["REGULATORY REVIEW"]
        direction TB
        R1[MA Application]
        R2[CHMP/Committee Review]
        R3[Committee Opinions<br/>Meeting Minutes]

        R1 --> R2
        R2 --> R3
    end

    subgraph Authorization["AUTHORIZATION"]
        direction TB
        A1[EC/NCA Decision]
        A2[Marketing Authorization<br/>Granted]

        A1 --> A2
    end

    subgraph PostMarket["POST-MARKET PHASE<br/>(Approved Drugs)"]
        direction TB
        P1[Article 57 Database<br/>SPOR System]
        P2[EPAR Published]
        P3[EudraVigilance<br/>Safety Monitoring]
        P4[Variations & Renewals]

        P1 --> P2
        P2 --> P3
        P3 --> P4
        P4 --> P1
    end

    Development --> Review
    Review --> Authorization
    Authorization --> PostMarket

    style Development fill:#e1bee7
    style Review fill:#fff59d
    style Authorization fill:#c8e6c9
    style PostMarket fill:#81d4fa
```

---

## Key Decision Points in Drug Approval

```mermaid
flowchart TD
    Start([Drug Development Initiation]) --> Q1{Is product for<br/>rare disease?}

    Q1 -->|Yes| Orphan[Apply for Orphan<br/>Designation]
    Q1 -->|No| Q2

    Orphan --> OrphanDB[(Orphan Register)]
    OrphanDB --> Q2

    Q2{Is product<br/>high priority?}
    Q2 -->|Yes| PRIME[Apply for PRIME]
    Q2 -->|No| Trials

    PRIME --> PrimeDB[(PRIME Database)]
    PrimeDB --> Trials

    Trials[Conduct Clinical Trials<br/>Register in CTIS]
    Trials --> TrialsDB[(CTIS Database)]

    TrialsDB --> Q3{Trial Results<br/>Positive?}

    Q3 -->|Yes| MAApp[Submit Marketing<br/>Authorization Application]
    Q3 -->|No| EndNo([Development Stops])

    MAApp --> Q4{Which procedure<br/>to choose?}

    Q4 -->|Mandatory Centralized<br/>biotech, orphan,<br/>advanced therapy| Central[Centralized Procedure<br/>EMA/CHMP]
    Q4 -->|Optional Centralized<br/>new active substance| Central
    Q4 -->|Multiple EU countries| MRP[Mutual Recognition<br/>or Decentralized<br/>Procedure]
    Q4 -->|Single country| National[National Procedure]

    Central --> CHMPRev[CHMP Scientific<br/>Assessment]
    CHMPRev --> Q5{CHMP Opinion}

    Q5 -->|Positive| ECDec[European Commission<br/>Decision]
    Q5 -->|Negative| Appeal{Appeal or<br/>Re-examination?}

    Appeal -->|Yes| CHMPRev
    Appeal -->|No| EndNo

    MRP --> RMS[Reference Member State<br/>Assessment]
    RMS --> CMS[Concerned Member States<br/>Review]
    CMS --> Q6{Agreement?}

    Q6 -->|Yes| Approved
    Q6 -->|No| Referral[Referral to CHMP]
    Referral --> CHMPRev

    National --> NCADec[National Authority<br/>Decision]
    NCADec --> Q7{Approved?}
    Q7 -->|Yes| Approved
    Q7 -->|No| EndNo

    ECDec --> Approved[Marketing Authorization<br/>Granted]

    Approved --> Art57[(Article 57 Database<br/>SPOR System<br/>EPAR)]

    Art57 --> Market[Product Launched<br/>in Market]

    Market --> Monitoring[Continuous<br/>Pharmacovigilance]

    Monitoring --> EudraVig[(EudraVigilance)]

    EudraVig --> Q8{Safety Issues<br/>Detected?}

    Q8 -->|Yes| PRACRev[PRAC Assessment]
    Q8 -->|No| Q9

    PRACRev --> Q9{Action Required?}

    Q9 -->|Update Product Info| Variation[Variation Application]
    Q9 -->|Suspend/Revoke| Suspended[Authorization<br/>Suspended/Revoked]
    Q9 -->|No Action| Market

    Variation --> Art57Update[(Article 57<br/>Updated)]
    Art57Update --> Market

    Market --> Q10{5-Year Renewal<br/>Due?}

    Q10 -->|Yes| Renewal[Renewal Assessment]
    Q10 -->|No| Market

    Renewal --> Q11{Renewal<br/>Approved?}

    Q11 -->|Yes| Art57Update
    Q11 -->|No| Suspended

    Suspended --> EndSuspended([Authorization Ended])

    style Start fill:#e1f5e1
    style Approved fill:#c8e6c9
    style Market fill:#c8e6c9
    style EndNo fill:#ffcdd2
    style EndSuspended fill:#ffcdd2
    style Suspended fill:#ffcdd2

    style OrphanDB fill:#bbdefb
    style PrimeDB fill:#bbdefb
    style TrialsDB fill:#bbdefb
    style Art57 fill:#bbdefb
    style EudraVig fill:#bbdefb
    style Art57Update fill:#bbdefb
```

---

## Data Accessibility Matrix

| **EMA Database** | **Public Access** | **API Available** | **Bulk Download** | **Data Type** |
|------------------|-------------------|-------------------|-------------------|---------------|
| **Article 57** | ✅ Yes | ❌ No | ✅ Excel (Monthly) | Approved drugs |
| **SPOR RMS** | ✅ Yes | ✅ FHIR API | ✅ CSV | Terminologies |
| **SPOR SMS/OMS/PMS** | ❌ Restricted | ✅ Yes (Industry) | ❌ No | Substances/Products |
| **CTIS** | ✅ Yes | ⚠️ Planned | ❌ No | Clinical trials |
| **EudraCT** | ✅ Yes | ✅ XML Feed | ⚠️ Partial | Legacy trials |
| **EudraVigilance (Public)** | ✅ Yes | ❌ No | ✅ Excel | ADR statistics |
| **EudraVigilance (Full)** | ❌ Restricted | ✅ Yes (MAH/NCA) | ✅ Yes | Individual ICSRs |
| **Orphan Register** | ✅ Yes | ❌ No | ⚠️ Manual export | Orphan drugs |
| **PRIME** | ✅ Yes | ❌ No | ⚠️ Manual export | Priority medicines |
| **EPAR** | ✅ Yes | ❌ No | ✅ PDF | Assessment reports |

---

## Process Timeline Summary

```mermaid
gantt
    title Drug Development to Market Authorization Timeline
    dateFormat YYYY-MM
    axisFormat %Y

    section Pre-Clinical
    Drug Discovery & Pre-Clinical       :2020-01, 2022-12

    section Clinical Development
    Phase I Trials                      :2021-06, 2022-12
    Phase II Trials                     :2022-06, 2024-06
    Phase III Trials                    :2023-06, 2026-06

    section Regulatory
    MA Application Preparation          :2025-12, 2026-06
    CHMP Review (210 days)              :2026-06, 2027-01
    EC Decision (67 days)               :2027-01, 2027-03

    section Post-Approval
    Market Launch                       :2027-03, 2027-06
    Pharmacovigilance (Continuous)      :2027-03, 2032-03
    First 5-Year Renewal                :2032-03, 2032-06
```

---

## Regulatory Pathway Comparison

| **Aspect** | **Centralized Procedure** | **MRP/DCP** | **National Procedure** |
|------------|--------------------------|-------------|------------------------|
| **Authority** | EMA (CHMP) + European Commission | RMS + CMS (NCAs) | Single NCA |
| **Geographic Scope** | All EU/EEA countries | Selected EU countries | Single country |
| **Timeline** | 210 days (CHMP review) | 90 days (RMS) + 30 days (CMS) | Varies by country |
| **Database Entry** | Article 57 (immediate) | Article 57 (after NCA approval) | National DB + Article 57 |
| **Mandatory For** | Biotech, orphan, advanced therapies | Optional for most products | Generic, established products |
| **Scientific Assessment** | CHMP single assessment | RMS assessment, CMS endorsement | National assessment |

---

## Notes on Using This Flowchart

1. **Color Coding:**
   - 🟢 Green: Approval/Success states
   - 🔴 Red: Refusal/Termination states
   - 🔵 Blue: Database/Data systems
   - 🟡 Yellow: Decision points/Review stages
   - 🟣 Purple: Pipeline/Development stages

2. **Database References:**
   - **CTIS**: EU Clinical Trials Information System (new system, post-2022)
   - **EudraCT**: Legacy clinical trials database (pre-2022 trials)
   - **SPOR**: Substance, Product, Organisation, Referential system (IDMP implementation)
   - **Article 57**: Legal requirement for EMA to maintain EU medicines register
   - **EudraVigilance**: Pharmacovigilance database for adverse drug reactions

3. **Key Committees:**
   - **CHMP**: Committee for Medicinal Products for Human Use
   - **PRAC**: Pharmacovigilance Risk Assessment Committee
   - **COMP**: Committee for Orphan Medicinal Products
   - **CAT**: Committee for Advanced Therapies
   - **PDCO**: Paediatric Committee

4. **Procedure Types:**
   - **Centralized**: Single EU-wide authorization via EMA
   - **MRP**: Mutual Recognition Procedure (one RMS, multiple CMS)
   - **DCP**: Decentralised Procedure (simultaneous application to multiple countries)
   - **National**: Single country authorization

---

## Related Documentation

- [EMA Regulatory Framework Data Sources](./EMA_Regulatory_Framework_Data_Sources.md) - Comprehensive guide to data sources by regulatory level
- [EMA Data Access Guide](./README.md) - APIs, downloads, and programmatic access methods

---

## References

- **EMA Website**: https://www.ema.europa.eu/
- **CTIS Public Portal**: https://euclinicaltrials.eu/
- **Article 57 Database**: https://www.ema.europa.eu/en/medicines
- **EudraVigilance Public**: http://www.adrreports.eu/
- **SPOR Portal**: https://spor.ema.europa.eu/

---

**Last Updated**: December 2024
