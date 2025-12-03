# Regulatory & Clinical Trials Data Access Guide

## Overview

This repository contains comprehensive guides for accessing regulatory and clinical trial data from various sources worldwide.

**Available Guides:**
- **[EMA (European Medicines Agency) Data Access](#ema-data-access-guide)** - This document (APIs, downloads, and access methods for EU regulatory data)
- **[China Clinical Trials Data Access](./China_Clinical_Trials_Data_Access.md)** - Comprehensive guide for accessing Chinese clinical trial registries (chinadrugtrials.org.cn and ChiCTR)
- **[NMPA Drug Registration Data Access](./NMPA_Drug_Registration_Data_Access.md)** - Complete guide for accessing NMPA (China) approved drugs database, including web scraping techniques and commercial alternatives

---

# EMA Data Access Guide

## Table of Contents
1. [EMA Central Databases](#ema-central-databases)
2. [Clinical Trials Data](#clinical-trials-data)
3. [Safety & Pharmacovigilance](#safety--pharmacovigilance)
4. [SPOR Master Data (IDMP)](#spor-master-data-idmp)
5. [National Competent Authorities](#national-competent-authorities)
6. [EDQM Quality Standards](#edqm-quality-standards)
7. [Data Integration & Best Practices](#data-integration--best-practices)

---

## EMA CENTRAL DATABASES

### 1. Article 57 Database (EU Medicines Register)
**All authorized medicines in the EU**

#### Access Methods:

**A. Web Search Interface**
- **URL:** https://www.ema.europa.eu/en/medicines
- **Search by:** Product name, active substance, therapeutic area, authorization type
- **Filters:** Human/veterinary, marketing authorization status, orphan designation
- **Output:** HTML product pages with links to EPAR, SmPC, labeling

**B. Download Options**
- **Excel Export (Monthly):**
  - URL: https://www.ema.europa.eu/en/medicines/download-medicine-data
  - Format: `.xlsx` file with all EU authorized medicines
  - Contains: Product name, INN, MAH, authorization date, ATC code, therapeutic indication summary
  - **Update Frequency:** Monthly (typically first week of month)

**C. API Access** ⚠️ **Limited Official API**
- ✅ **Open Medicines API (Community Project):**
  - Maintained by various open data initiatives
  - Example: https://open.fda.gov/ (US) - EU has no direct equivalent
  - **EMA does NOT currently provide a RESTful API**

**D. Programmatic Access via Web Scraping**
```python
# Example using BeautifulSoup/Selenium
# Note: Check EMA robots.txt and terms of service

import requests
from bs4 import BeautifulSoup

base_url = "https://www.ema.europa.eu/en/medicines/human/EPAR/"
# Individual product pages can be scraped
# Recommended: Use official Excel export instead
```

**E. EPAR (European Public Assessment Report) Downloads**
- **Access:** Direct PDF download from product pages
- **URL Pattern:** `https://www.ema.europa.eu/en/medicines/human/EPAR/[product-name]`
- **Contains:** Scientific assessment, clinical data summaries, benefit-risk analysis
- **Format:** PDF (no structured API)

---

### 2. SPOR (Substance, Product, Organisation, Referential) Portal
**IDMP-compliant structured master data**

#### Access Methods:

**A. SPOR Portal (Industry Access)**
- **URL:** https://spor.ema.europa.eu/
- **Authentication:** EMA account required (MAH, applicants, regulatory authorities)
- **Access Levels:**
  - **RMS (Referentials):** Public access to controlled vocabularies
  - **SMS (Substances):** Requires authentication for detailed substance data
  - **OMS (Organisations):** Restricted to regulatory network
  - **PMS (Products):** Restricted to MAH and competent authorities

**B. Public RMS Browser**
- **URL:** https://spor.ema.europa.eu/rmswi/
- **Access:** Open (no login required)
- **Data Available:**
  - Controlled terminology lists
  - Value sets and code systems
  - Route of administration codes
  - Unit of measurement codes
  - Pharmaceutical dose form codes
- **Format:** Web interface (searchable)
- **Download:** CSV/Excel exports available for some lists

**C. API Access** ✅ **Available for RMS**
- **FHIR-based API** (HL7 FHIR standard for RMS terminologies)
  - **Base URL:** `https://spor.ema.europa.eu/rmswi/api/`
  - **Endpoints:**
    - `/ValueSet` - Retrieve value sets
    - `/CodeSystem` - Retrieve code systems
    - `/ConceptMap` - Retrieve mappings between code systems
  - **Format:** JSON/XML (FHIR-compliant)
  - **Authentication:** Not required for public RMS data

**Example API Call:**
```bash
# Get all value sets
curl -X GET "https://spor.ema.europa.eu/rmswi/api/ValueSet" \
  -H "Accept: application/fhir+json"

# Get specific value set (e.g., routes of administration)
curl -X GET "https://spor.ema.europa.eu/rmswi/api/ValueSet/route-of-administration" \
  -H "Accept: application/fhir+json"
```

**D. SMS (Substance Management) - Restricted**
- **Access:** Industry submission portal (MAH only)
- **No public API currently available**
- **Public subset available via Article 57 database (active substance names)**

---

## CLINICAL TRIALS DATA

### 3. EU Clinical Trials Information System (CTIS)
**All clinical trials under Regulation (EU) 536/2014**

#### Access Methods:

**A. Public Search Interface**
- **URL:** https://euclinicaltrials.eu/
- **Search by:** EudraCT number, sponsor, condition, IMP name
- **Filters:** Trial status, phase, country, age group
- **Launch Date:** January 2022 (still in transition from EudraCT)

**B. Download Options**
- ✅ **Trial-Level Data Export:**
  - Available on individual trial pages
  - Format: PDF summary (protocol, results)
  - No bulk download option currently

**C. API Access** ⚠️ **Limited - Under Development**
- **Current Status:** No official public API as of 2024
- **Planned:** EMA has announced plans for structured data export (timeline TBD)
- **Workaround:** Web scraping (check terms of service)

**D. Programmatic Access**
```python
# Example: Scraping CTIS (use responsibly)
import requests

# Search endpoint (inspect network traffic for exact parameters)
search_url = "https://euclinicaltrials.eu/ctis-public/search"
params = {
    "sponsorName": "Pfizer",
    "status": "Ongoing"
}
# Note: This is illustrative - actual API not publicly documented
```

---

### 4. EudraCT (Legacy Clinical Trials Database)
**Clinical trials authorized before CTIS**

#### Access Methods:

**A. Public Register**
- **URL:** https://www.clinicaltrialsregister.eu/
- **Search by:** EudraCT number, sponsor, medical condition, IMP
- **Coverage:** Trials started before Jan 2023 (transition period)

**B. Download Options**
- ✅ **Individual Trial XML:**
  - Available on trial result pages
  - Format: XML (structured)
  - URL pattern: `https://www.clinicaltrialsregister.eu/ctr-search/trial/[EudraCT-number]/results`

**C. API Access** ✅ **Yes - XML Export**
```bash
# Get trial results in XML format
curl "https://www.clinicaltrialsregister.eu/ctr-search/rest/feed/bydates?query=&dateFrom=2020-01-01&dateTo=2024-12-31" \
  -o trials.xml
```

**Parameters:**
- `dateFrom` / `dateTo` - Filter by trial registration date
- `query` - Search terms (sponsor, condition, IMP)
- Output: Atom feed with links to individual trial XMLs

**D. Bulk Data**
- ⚠️ No official bulk download
- Workaround: Iterate through date ranges and aggregate

---

## SAFETY & PHARMACOVIGILANCE

### 5. EudraVigilance (ADR Database)

#### Public Access:

**A. ADR Reporting Interface (Public)**
- **URL:** http://www.adrreports.eu/
- **Search by:** Active substance, product name, reaction
- **Data:** Aggregated statistics (line listings - number of cases by age, sex, seriousness)
- **Format:** HTML tables, Excel export

**B. Download Options**
- ✅ **Line Listing Export:**
  - Available for each search query
  - Format: Excel (.xlsx)
  - Contains: Number of cases (not individual ICSRs)

**C. API Access** ❌ **No Public API**
- Public interface does not provide API
- Data must be downloaded manually via web interface

**D. Full Database Access** ⚠️ **Restricted**
- **Who:** MAH, regulatory authorities, research organizations (with approval)
- **How:** Apply for access via EMA
- **Format:** E2B(R3) XML (individual case safety reports)
- **Portal:** EudraVigilance Medicinal Product Dictionary (EVMPD) portal
- **Note:** Requires signed data access agreement

---

### 6. PSUR Repository (Periodic Safety Update Reports)
**Access:** ❌ **Confidential (MAH and authorities only)**

---

## SPOR MASTER DATA (IDMP)

### 7. Organisation Management System (OMS)
**Manufacturing sites, MAHs, sponsors**

**Access:** ⚠️ **Restricted to regulatory network**
- No public API
- Partial data available through Article 57 database (MAH names)
- Full manufacturing site data: restricted

---

### 8. Product Management System (PMS)
**Structured IDMP product data**

**Access:** ❌ **Not yet publicly available**
- Currently used for regulatory submissions
- Public interface planned (timeline TBD)
- When available, expected to provide:
  - PhPID (Pharmaceutical Product ID)
  - MPID (Medicinal Product ID)
  - PCID (Packaged Medicinal Product ID)

---

## NATIONAL COMPETENT AUTHORITIES

### 9. National Medicines Databases

#### Germany - BfArM
**URL:** https://www.bfarm.de/

**PharmNet Bund:**
- **URL:** https://www.pharmnet-bund.de/
- **Search:** Product name, active ingredient, ATC code
- **API:** ❌ No official API
- **Download:** ✅ Bulk data available as XML
  - URL: https://www.bfarm.de/DE/Arzneimittel/Arzneimittelinformationen/_node.html
  - Format: XML files (updated regularly)

---

#### France - ANSM
**URL:** https://ansm.sante.fr/

**Medicines Database:**
- **URL:** https://base-donnees-publique.medicaments.gouv.fr/
- **Search:** Product name, active substance, CIS code (French MA number)
- **API:** ✅ **Open Data API Available**
  - **Base URL:** `https://base-donnees-publique.medicaments.gouv.fr/telechargement.php`
  - **Format:** CSV files (updated daily)
  - **Files:**
    - `CIS_bdpm.txt` - Product information
    - `CIS_COMPO_bdpm.txt` - Composition
    - `CIS_HAS_SMR_bdpm.txt` - HAS (reimbursement) opinions
    - `CIS_GENER_bdpm.txt` - Generic groups

**Download Example:**
```bash
# Download all medicines data
wget https://base-donnees-publique.medicaments.gouv.fr/telechargement.php?fichier=CIS_bdpm.txt

# Download composition data
wget https://base-donnees-publique.medicaments.gouv.fr/telechargement.php?fichier=CIS_COMPO_bdpm.txt
```

---

#### Netherlands - CBG-MEB
**URL:** https://www.cbg-meb.nl/

**Geneesmiddeleninformatiebank:**
- **URL:** https://www.geneesmiddeleninformatiebank.nl/
- **Search:** Product name, RVG number (Dutch MA number), active ingredient
- **API:** ❌ No official API
- **Download:** Limited export (per product)

---

#### Spain - AEMPS
**URL:** https://www.aemps.gob.es/

**CIMA (Centro de Información online de Medicamentos):**
- **URL:** https://cima.aemps.es/cima/
- **Search:** Product name, national code, active principle
- **API:** ✅ **RESTful API Available**
  - **Base URL:** `https://cima.aemps.es/cima/rest/`
  - **Endpoints:**
    - `/medicamento` - Medicines
    - `/medicamentos` - List of medicines
    - `/presentacion` - Product presentations
  - **Authentication:** Not required
  - **Format:** JSON

**Example API Calls:**
```bash
# Search for medicines by name
curl "https://cima.aemps.es/cima/rest/medicamentos?nombre=paracetamol" \
  -H "Accept: application/json"

# Get specific medicine by national code
curl "https://cima.aemps.es/cima/rest/medicamento?cn=12345" \
  -H "Accept: application/json"
```

---

#### Italy - AIFA
**URL:** https://www.aifa.gov.it/

**Farmaci Database:**
- **URL:** https://farmaci.agenziafarmaco.gov.it/
- **Search:** Product name, AIC (Italian MA number), active ingredient
- **API:** ❌ No official API
- **Download:** ✅ Excel export available for search results

---

#### United Kingdom - MHRA (Post-Brexit)
**URL:** https://www.gov.uk/government/organisations/medicines-and-healthcare-products-regulatory-agency

**Products Database:**
- **URL:** https://products.mhra.gov.uk/
- **Search:** Product name, active substance, PL number
- **API:** ❌ No official API
- **Download:** ✅ Excel export for search results

**Yellow Card (ADR) Data:**
- **URL:** https://yellowcard.mhra.gov.uk/
- **API:** ❌ No public API
- **Download:** ✅ Drug Analysis Prints (PDFs) available per product

---

## EDQM QUALITY STANDARDS

### 10. European Pharmacopoeia Database

**URL:** https://www.edqm.eu/

**A. Online Database (PHEUR)**
- **Access:** 💰 **Subscription Required**
- **URL:** https://pheur.edqm.eu/home
- **Contains:** Full monographs, general chapters, reagents
- **Format:** HTML/PDF

**B. Certificate of Suitability (CEP) Registry**
- **URL:** https://www.edqm.eu/en/european-pharmacopoeia-9th-edition-1563.html
- **Access:** ✅ Free public search
- **Search by:** Substance name, CEP holder, CEP number
- **Download:** Individual CEP certificates (PDF)

**C. API Access**
- ❌ No official API
- CEP registry: manual search only

---

## DATA INTEGRATION & BEST PRACTICES

### Combining Data Sources

**Recommended Workflow for Approved Drugs:**
1. **Start with EMA Article 57 Database** (monthly Excel export)
2. **Enrich with SPOR RMS** (controlled vocabularies via API)
3. **Add Safety Data from EudraVigilance** (manual export per product)
4. **Country-Specific Data from NCAs** (France ANSM API, Spain CIMA API)
5. **Quality Standards from EDQM** (CEP registry)

**Recommended Workflow for Pipeline Drugs:**
1. **CTIS Public Register** (manual search or scraping)
2. **EudraCT XML Feeds** (date-range queries)
3. **EMA Orphan Register** (manual search)
4. **PRIME Scheme Products** (EMA website)
5. **CHMP Meeting Minutes** (EMA website - manual review)

---

### Data Refresh Frequencies

| **Source** | **Update Frequency** | **Access Method** |
|-----------|---------------------|------------------|
| Article 57 Database | Monthly | Excel download |
| CTIS | Real-time | Web search |
| EudraCT | Weekly | XML feed |
| EudraVigilance | Weekly | Manual export |
| SPOR RMS | Quarterly | API |
| ANSM (France) | Daily | CSV download |
| CIMA (Spain) | Daily | API |

---

### Authentication & Access Requirements

**No Authentication Required:**
- ✅ EMA Article 57 Database
- ✅ CTIS public search
- ✅ EudraCT public register
- ✅ EudraVigilance public interface (adrreports.eu)
- ✅ SPOR RMS browser
- ✅ ANSM open data downloads
- ✅ CIMA API

**Authentication Required:**
- 🔐 SPOR SMS/OMS/PMS (industry/regulatory only)
- 🔐 EudraVigilance full database (application required)
- 🔐 EDQM online database (subscription)

---

### Legal & Terms of Use

**Data Reuse:**
- ✅ EMA data: Generally open for reuse (Creative Commons or similar)
- ✅ ANSM data: Open Data License (France)
- ✅ CIMA data: Open access, check attribution requirements
- ⚠️ EDQM data: Copyrighted, subscription-based

**Web Scraping:**
- Check `robots.txt` for each site
- Respect rate limits
- Prefer official APIs or downloads when available
- Do not overwhelm servers

**Example robots.txt check:**
```bash
curl https://www.ema.europa.eu/robots.txt
```

---

### Python Integration Example

```python
import requests
import pandas as pd
from datetime import datetime

# 1. Download EMA Article 57 Data (replace with actual download link)
ema_excel_url = "https://www.ema.europa.eu/documents/other/eu-medicines-download.xlsx"
df_ema = pd.read_excel(ema_excel_url)

# 2. Query SPOR RMS API for route codes
spor_api = "https://spor.ema.europa.eu/rmswi/api/ValueSet/route-of-administration"
response = requests.get(spor_api, headers={"Accept": "application/fhir+json"})
routes = response.json()

# 3. Query ANSM (France) for national products
ansm_url = "https://base-donnees-publique.medicaments.gouv.fr/telechargement.php?fichier=CIS_bdpm.txt"
df_ansm = pd.read_csv(ansm_url, sep='\t', encoding='latin-1')

# 4. Query CIMA (Spain) API
cima_api = "https://cima.aemps.es/cima/rest/medicamentos"
params = {"nombre": "paracetamol"}
response = requests.get(cima_api, params=params)
spanish_products = response.json()

# 5. Merge and analyze
# Example: Find products authorized in both EU and Spain
# ...analysis code...

print(f"EMA Products: {len(df_ema)}")
print(f"ANSM Products: {len(df_ansm)}")
print(f"CIMA Search Results: {len(spanish_products)}")
```

---

### R Integration Example

```r
library(httr)
library(jsonlite)
library(readxl)

# 1. Download EMA Article 57 Data
ema_url <- "https://www.ema.europa.eu/documents/other/eu-medicines-download.xlsx"
download.file(ema_url, destfile = "ema_medicines.xlsx")
df_ema <- read_excel("ema_medicines.xlsx")

# 2. Query CIMA API (Spain)
cima_api <- "https://cima.aemps.es/cima/rest/medicamentos"
response <- GET(cima_api, query = list(nombre = "paracetamol"))
spanish_products <- fromJSON(content(response, "text"))

# 3. Query ANSM (France)
ansm_url <- "https://base-donnees-publique.medicaments.gouv.fr/telechargement.php?fichier=CIS_bdpm.txt"
df_ansm <- read.delim(ansm_url, sep = "\t", fileEncoding = "latin1")

# 4. Analysis
cat("EMA Products:", nrow(df_ema), "\n")
cat("ANSM Products:", nrow(df_ansm), "\n")
cat("CIMA Results:", length(spanish_products$resultados), "\n")
```

---

## QUICK REFERENCE: Data Access Summary

| **Data Source** | **URL** | **API** | **Bulk Download** | **Auth Required** |
|----------------|---------|---------|------------------|------------------|
| EMA Article 57 | ema.europa.eu/medicines | ❌ | ✅ Excel | ❌ |
| CTIS | euclinicaltrials.eu | ❌ | ❌ | ❌ |
| EudraCT | clinicaltrialsregister.eu | ✅ XML | ⚠️ Partial | ❌ |
| EudraVigilance Public | adrreports.eu | ❌ | ✅ Excel | ❌ |
| SPOR RMS | spor.ema.europa.eu/rmswi | ✅ FHIR | ✅ CSV | ❌ |
| ANSM (France) | base-donnees-publique.medicaments.gouv.fr | ✅ CSV | ✅ CSV | ❌ |
| CIMA (Spain) | cima.aemps.es | ✅ JSON | ❌ | ❌ |
| BfArM (Germany) | pharmnet-bund.de | ❌ | ✅ XML | ❌ |
| CBG-MEB (Netherlands) | geneesmiddeleninformatiebank.nl | ❌ | ❌ | ❌ |
| AIFA (Italy) | farmaci.agenziafarmaco.gov.it | ❌ | ✅ Excel | ❌ |
| MHRA (UK) | products.mhra.gov.uk | ❌ | ✅ Excel | ❌ |
| EDQM | edqm.eu | ❌ | ❌ | 🔐 |

---

## SUPPORT & DOCUMENTATION

**EMA Data Support:**
- Email: data@ema.europa.eu
- Helpdesk: https://www.ema.europa.eu/en/about-us/contacts

**SPOR Support:**
- Portal: https://spor.ema.europa.eu/
- Helpdesk: Via SPOR portal (login required)

**National Authority Contacts:**
- Check individual NCA websites for support contacts

---

## UPDATES & CHANGELOG

**Last Updated:** December 2024

**Key Changes to Monitor:**
- CTIS ongoing deployment (full implementation expected 2025)
- SPOR PMS public interface (timeline TBD)
- EMA Data Hub initiatives (enhanced data access being developed)
- National API developments (more countries adopting open APIs)

---

## CONTRIBUTING

If you find new APIs or data access methods, please contribute to this guide!

**Areas needing updates:**
- API endpoints for emerging national databases
- Changes to EMA data access policies
- New bulk download options

---

## LICENSE

This guide is provided for informational purposes. Always check individual data source terms of use before accessing or redistributing data.

**Data Sources:**
- EMA data: Check EMA copyright and reuse policy
- National databases: Check individual NCA terms
- EDQM: Subscription-based, copyrighted content

---

**Questions or corrections?** Open an issue or submit a pull request.
