# EMA Regulatory Framework: Approved vs Pipeline Drugs - Data Sources by Level

## Overview
This document maps the European regulatory landscape for pharmaceuticals, distinguishing between:
- **APPROVED DRUGS**: Products with valid Marketing Authorization (MA)
- **PIPELINE DRUGS**: Products in development, clinical trials, or under regulatory review

---

## LEVEL 1: EU LEGISLATIVE FRAMEWORK

### Legal Basis & Standards

**For APPROVED Drugs:**
- Defines post-authorization obligations
- Sets requirements for variations, renewals, and lifecycle management
- Establishes pharmacovigilance requirements (PSURs, RMPs)
- ISO IDMP Standards provide structured data format for marketed products

**For PIPELINE Drugs:**
- Sets clinical trial requirements and authorization procedures
- Defines pre-market data requirements (quality, safety, efficacy)
- Establishes pediatric investigation plans (PIPs) and orphan designation criteria
- ISO IDMP Standards define future data structure for submissions

**Key Data Provided:**
- ✅ Legal definitions and classification systems
- ✅ Data requirements for regulatory submissions
- ✅ Quality standards (Ph. Eur., GMP, GCP)
- ✅ Framework for data exchange between authorities

---

## LEVEL 2: EU REGULATORY COORDINATION BODIES

### European Commission (DG SANTE)

**For APPROVED Drugs:**
- Final Marketing Authorization Decisions (EU-wide)
- Product Information approval (SmPC, labels, PIL)
- Transparency register of authorized products
- Regulatory framework updates affecting marketed products

**For PIPELINE Drugs:**
- Scientific advice eligibility and framework
- Orphan designation decisions
- Pediatric investigation plan (PIP) decisions
- Innovation task force support

**Key Data Provided:**
- ✅ EU Register of authorized medicinal products
- ✅ Official decisions and legal opinions
- ✅ Orphan drug designations (granted/revoked)
- ✅ PIP decisions and modifications

### European Directorate for Quality of Medicines (EDQM)

**For APPROVED Drugs:**
- European Pharmacopoeia standards (active substances, excipients)
- Certificate of Suitability (CEP) registry for approved substances
- Quality monographs referenced in marketing authorizations

**For PIPELINE Drugs:**
- Draft monographs for substances in development
- Quality standards for investigational medicinal products (IMPs)
- Reference standards for analytical testing

**Key Data Provided:**
- ✅ Ph. Eur. monographs database
- ✅ CEP registry (searchable by substance)
- ✅ Quality standard specifications
- ✅ **Website:** www.edqm.eu/database

---

## LEVEL 3: EUROPEAN MEDICINES AGENCY (EMA)
**Website:** www.ema.europa.eu

### For APPROVED Drugs

#### Article 57 Database
**Purpose:** Legal requirement for EMA to maintain database of all authorized medicines in EU

**Data Available:**
- ✅ Product names (brand + INN)
- ✅ Marketing Authorization Holder (MAH)
- ✅ Active substances
- ✅ Therapeutic indications
- ✅ Authorization dates and status
- ✅ Product information (SmPC, EPAR, labels, PIL)
- ✅ Authorization type (Centralized, MRP, DCP, National)
- ✅ Post-authorization changes (variations)

**Access:** Public website search + downloadable datasets

#### SPOR (Substance, Product, Organisation, Referential) Master Data
**Purpose:** IDMP implementation for structured, standardized product data

**Data Modules:**
- **RMS (Referentials Management System):** Controlled vocabularies, codes
- **SMS (Substance Management System):** All active substances with unique identifiers
- **OMS (Organization Management System):** MAH, manufacturers, sites
- **PMS (Product Management System):** Structured product data (formulation, packaging, routes)

**Data Quality:**
- ✅ IDMP-compliant structured data
- ✅ Unique identifiers (PhPID, MPID, PCID)
- ✅ Linkage to manufacturing sites and MAHs
- ✅ **Access:** EU PMS data portal (industry submission), public data through Article 57 DB

#### EudraVigilance Database
**Purpose:** Post-marketing safety surveillance

**Data Available:**
- ✅ Adverse drug reaction (ADR) reports
- ✅ Individual Case Safety Reports (ICSRs)
- ✅ Periodic Safety Update Reports (PSURs)
- ✅ Signal detection and risk management plans
- ✅ Safety referrals and PRAC recommendations

**Access:**
- Public access to ADR statistics (adrreports.eu)
- Full ICSR database access for regulatory authorities and MAH only

#### EPAR (European Public Assessment Report)
**Data Available:**
- ✅ Scientific assessment summary
- ✅ Benefit-risk evaluation
- ✅ Clinical trial data summaries
- ✅ Quality assessment
- ✅ Conditions of approval
- ✅ Post-authorization measures

---

### For PIPELINE Drugs

#### EU Clinical Trials Information System (CTIS)
**Purpose:** Central system for clinical trial applications under Regulation (EU) 536/2014

**Data Available:**
- ✅ Clinical trial protocols
- ✅ Trial status (authorized, ongoing, completed)
- ✅ Study design and endpoints
- ✅ Recruitment status
- ✅ Investigational medicinal product (IMP) details
- ✅ Results summaries (for completed trials)

**Access:** Public register at https://euclinicaltrials.eu

#### EudraCT Database (Legacy - transitioning to CTIS)
**Data Available:**
- ✅ Clinical trials authorized before CTIS implementation
- ✅ EudraCT numbers for trial identification
- ✅ Protocol summaries
- ✅ Results (for trials meeting EU results posting requirements)

**Access:** Public register at https://eudract.ema.europa.eu

#### Orphan Drug Register
**Data Available:**
- ✅ Orphan designation status (active, withdrawn, expired)
- ✅ Rare disease condition
- ✅ Sponsor information
- ✅ Designation date and criteria met
- ✅ Market authorization status (if granted)

**Access:** Public orphan drug register on EMA website

#### Scientific Advice Registry
**Data Available (Limited Public Access):**
- ✅ Type of advice (quality, clinical, non-clinical)
- ✅ Therapeutic area
- ✅ Date of advice
- ⚠️ Detailed advice content: CONFIDENTIAL (only to sponsor)

#### PRIME (PRIority MEdicines) Scheme
**Data Available:**
- ✅ Products accepted into PRIME
- ✅ Therapeutic area
- ✅ Sponsor/applicant
- ✅ Target indication
- ✅ Status updates (in scheme, withdrawn, MA granted)

#### Committee Opinions & Meeting Minutes
**Data Available:**
- ✅ CHMP/COMP/CAT/PRAC meeting highlights
- ✅ Positive/negative opinions (pre-authorization)
- ✅ Products under review (if not confidential)
- ✅ Refusal opinions with public summaries

---

### EMA Committees - What They Provide

#### CHMP (Committee for Medicinal Products for Human Use)
- **Approved Drugs:** Post-authorization variations, renewals, safety reviews, referrals
- **Pipeline Drugs:** Scientific opinions on initial MA applications, protocol assistance

#### PRAC (Pharmacovigilance Risk Assessment Committee)
- **Approved Drugs:** Safety signal assessment, PSUR evaluation, RMP updates, Article 20 referrals
- **Pipeline Drugs:** Risk management plan (RMP) assessment during MA applications

#### COMP (Committee for Orphan Medicinal Products)
- **Approved Drugs:** Orphan status maintenance reviews
- **Pipeline Drugs:** Orphan designation applications, sponsor reviews

#### CAT (Committee for Advanced Therapies)
- **Approved Drugs:** Post-authorization monitoring of ATMPs (gene therapy, cell therapy, tissue engineering)
- **Pipeline Drugs:** ATMP classification, scientific opinions on development programs

#### PDCO (Paediatric Committee)
- **Approved Drugs:** Paediatric extension monitoring, compliance checks
- **Pipeline Drugs:** PIP agreement, modifications, waivers, deferrals

---

## LEVEL 4: COORDINATION NETWORKS

### Heads of Medicines Agencies (HMA)
**Website:** www.hma.eu

**For APPROVED Drugs:**
- Coordination of post-authorization harmonization
- Referral procedures coordination (CMDh - Coordination Group for Mutual Recognition and Decentralised Procedures)
- Product Information (PI) harmonization initiatives
- Worksharing inspection programs (GMP, GCP, pharmacovigilance)

**For PIPELINE Drugs:**
- Coordination of Mutual Recognition Procedure (MRP) and Decentralized Procedure (DCP) applications
- Parallel scientific advice coordination
- Joint clinical assessment discussions
- Best practice sharing for development programs

**Key Data Provided:**
- ✅ CMDh meeting agendas and outcomes
- ✅ Referral procedure summaries
- ✅ Worksharing inspection reports (limited access)
- ✅ Public statements on harmonized positions
- ⚠️ MRP/DCP specific procedural data often at NCA level

### European Medicines Regulatory Network (EMRN)
**Composition:** EMA + All NCAs + European Commission

**For APPROVED Drugs:**
- Shared pharmacovigilance data (EudraVigilance access for all NCAs)
- GMP/GDP non-compliance records (Eudragmdp)
- Rapid alert system for quality defects
- Centralized data on parallel distribution

**For PIPELINE Drugs:**
- Shared scientific expertise pools
- Clinical trial data sharing (via CTIS)
- Joint scientific advice programs
- Early dialogue initiatives (innovation task force)

**Key Data Provided:**
- ✅ Network-wide inspection databases (restricted access)
- ✅ Rapid alert notifications (quality defects, falsified medicines)
- ✅ Scientific resource allocation data
- ✅ Network strategy and work plans

---

## LEVEL 5: NATIONAL COMPETENT AUTHORITIES (NCAs)
*27 EU Member States + Iceland, Liechtenstein, Norway (EEA)*

### For APPROVED Drugs

#### National Marketing Authorization Procedures
**Data Available at NCA Level:**
- ✅ Nationally authorized products (not in Article 57 scope if purely national)
- ✅ Product information in local language(s)
- ✅ Local pricing and reimbursement status
- ✅ Distribution/supply data
- ✅ Local pharmacovigilance reports
- ✅ National recall and safety alerts
- ✅ Parallel import/distribution records

**Examples of NCA Databases:**
- **Germany (BfArM):** PharmNet Bund (national drug database)
- **France (ANSM):** Public medicines database
- **Netherlands (CBG-MEB):** Geneesmiddeleninformatiebank
- **Spain (AEMPS):** CIMA (Centro de Información online de Medicamentos)
- **Italy (AIFA):** Farmaci database

#### Inspection Data
**Data Available:**
- ✅ GMP inspection reports (manufacturing sites in country)
- ✅ GCP inspection outcomes (clinical trial sites)
- ✅ GDP compliance (wholesalers, distributors)
- ✅ Pharmacovigilance system inspections (MAH QPPV, PSMF)
- ⚠️ Full reports: restricted; summaries may be public

---

### For PIPELINE Drugs

#### Clinical Trial Authorization
**Data Available:**
- ✅ National clinical trial authorizations (pre-CTIS era)
- ✅ Ethics committee opinions
- ✅ Investigator site data (often not public)
- ✅ IMP manufacturing authorization status
- ✅ Trial amendments and status updates

**Key Sources:**
- National clinical trial registers (some countries maintain own databases)
- CTIS now consolidates this for trials under Regulation 536/2014

#### Scientific Advice at National Level
**Data Available:**
- ✅ Some NCAs offer national scientific advice
- ✅ Data usually confidential to sponsor
- ✅ May coordinate with EMA advice (parallel advice)

#### MRP/DCP Coordination
**Data Available:**
- ✅ Reference Member State (RMS) or Concerned Member State (CMS) role
- ✅ Assessment reports (RMS produces, shared with CMS)
- ✅ Day 120 list of questions
- ✅ Final approval or refusal decisions
- ⚠️ Procedural data may be restricted during application

---

## LEVEL 6: COUNTRY-SPECIFIC DATA & AUTHORITIES

### Key National Authorities (Examples)

#### Germany
- **BfArM (Federal Institute for Drugs and Medical Devices)**
  - Nationally authorized drugs
  - Clinical trial data (legacy)
  - GMP/GCP inspection reports
- **PEI (Paul-Ehrlich-Institut)** - for vaccines, blood products
- **DIMDI** - IDMP implementation and coding

#### France
- **ANSM (Agence nationale de sécurité du médicament)**
  - National authorizations
  - Pharmacovigilance data
  - Temporary use authorizations (ATU)
  - Shortage notifications

#### Netherlands
- **CBG-MEB (Medicines Evaluation Board)**
  - National products database
  - Clinical trial register
  - Often acts as RMS in MRP/DCP

#### Spain
- **AEMPS (Agencia Española de Medicamentos y Productos Sanitarios)**
  - CIMA database (comprehensive drug info)
  - Pricing data (integrated)
  - Clinical trials register

#### Italy
- **AIFA (Agenzia Italiana del Farmaco)**
  - National authorization database
  - Reimbursement class and pricing
  - Post-marketing surveillance (Italian Medicines Registry)

#### United Kingdom (Post-Brexit - EEA Observer Status)
- **MHRA (Medicines and Healthcare products Regulatory Authority)**
  - UK-specific marketing authorizations
  - Clinical trials database
  - Yellow Card pharmacovigilance data
  - Post-Brexit: separate regulatory pathway but aligned data standards

---

## DATA COMPARISON: APPROVED vs PIPELINE

| **Data Type** | **Approved Drugs** | **Pipeline Drugs** | **Primary Source** |
|---------------|-------------------|-------------------|-------------------|
| **Identity & Composition** | Full product data (SPOR, Article 57) | Limited to IMP details in clinical trials | EMA (Article 57, SPOR), NCAs |
| **Clinical Evidence** | Summary in EPAR | Detailed protocols in CTIS/EudraCT | EMA (EPAR, CTIS) |
| **Safety Data** | Real-world ADRs (EudraVigilance) | Clinical trial safety data | EMA (EudraVigilance), CTIS |
| **Quality/Manufacturing** | Approved manufacturing sites (SPOR OMS) | IMP manufacturing authorization | EMA (SPOR), NCAs (GMP inspections) |
| **Regulatory Status** | Current MA status, variations | Application stage, scientific advice status | EMA, NCAs |
| **Market Access** | Pricing, reimbursement | Not applicable | NCAs (country-specific) |
| **Availability** | Supply/shortage data | Trial recruitment status | NCAs (approved), CTIS (pipeline) |

---

## KEY DATABASES SUMMARY

### **Public Access (Open Data)**
1. **EMA Article 57 Database** - All EU authorized medicines
2. **EU Clinical Trials Register (CTIS)** - Clinical trials (euclinicaltrials.eu)
3. **EudraVigilance Public Interface** - ADR statistics (adrreports.eu)
4. **Orphan Drug Register** - Designated orphan medicines
5. **EDQM Database** - Ph. Eur. standards, CEPs
6. **National NCA Databases** - Country-specific products, pricing, reimbursement

### **Restricted Access (Industry/Regulatory)**
1. **SPOR Portal** - Full IDMP data submission and management (industry/MAH)
2. **EudraVigilance Full Database** - Individual case safety reports (MAH, NCAs)
3. **Eudragmdp** - GMP non-compliance database (NCAs, inspectorates)
4. **CTIS Sponsor Portal** - Clinical trial application and management
5. **Scientific Advice Content** - Detailed advice (confidential to sponsor)

### **Emerging/Under Development**
1. **EU PMS (Product Management System) - Public Interface** - IDMP-structured product data
2. **HMA MRP/DCP Database** - Centralized tracking of mutual recognition procedures
3. **EU CTR Results Database** - Mandatory clinical trial results publication (CTIS)

---

## PRACTICAL USE CASES

### **For Approved Drugs - Market Intelligence**
✅ Article 57 Database → Identify all approved indications, formulations, MAH
✅ SPOR → Detailed product characteristics, manufacturing sites
✅ EudraVigilance → Safety profile, ADR patterns
✅ EPAR → Clinical trial basis for approval, benefit-risk assessment
✅ NCA Databases → Pricing, reimbursement, market access per country

### **For Pipeline Drugs - Competitive Intelligence**
✅ CTIS/EudraCT → Ongoing trials, endpoints, sponsors
✅ Orphan Register → Rare disease programs, exclusivity potential
✅ PRIME → Products with accelerated assessment
✅ CHMP Opinions → Products nearing approval (positive opinions)
✅ Scientific Advice Registry → Therapeutic areas of development focus (limited info)

---

## NOTES ON DATA AVAILABILITY

**Transparency vs. Confidentiality:**
- EU regulation emphasizes transparency (Regulation 726/2004 Article 58a, Clinical Trials Regulation 536/2014)
- **Public by Default:** Product names, indications, trial results, safety data summaries
- **Confidential:** Commercial information, detailed clinical data, scientific advice specifics, ongoing assessment details

**IDMP Implementation:**
- Ongoing transition to full ISO IDMP compliance
- SPOR data currently most complete for centrally authorized products
- National products being integrated progressively

**Data Lag:**
- Some databases updated in real-time (e.g., CTIS trial status)
- Others updated periodically (e.g., Article 57 exports may be monthly)
- Always check "last updated" timestamps

---

## CONCLUSION

The EMA regulatory framework provides **rich, multi-layered data** across the pharmaceutical lifecycle:

- **Levels 1-2** provide the legal and quality standards framework
- **Level 3 (EMA)** is the **primary data hub** for EU-wide authorized products and clinical development
- **Levels 4-5** coordinate across member states and provide national-level granularity
- **Level 6** delivers country-specific market access, pricing, and local implementation data

**For approved drugs**, the Article 57 Database, SPOR, EudraVigilance, and EPARs are the gold standard sources.

**For pipeline drugs**, CTIS, Orphan Register, PRIME, and CHMP opinions offer the most comprehensive view of products in development.

Combining data across levels provides a complete regulatory and commercial intelligence picture.
