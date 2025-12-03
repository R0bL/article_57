# NMPA Drug Registration Data Access Guide
## National Medical Products Administration (China) - Approved Drugs Database

## Table of Contents
1. [Overview](#overview)
2. [Official NMPA Databases](#official-nmpa-databases)
3. [CDE (Center for Drug Evaluation) Resources](#cde-center-for-drug-evaluation-resources)
4. [Access Methods & Technical Approaches](#access-methods--technical-approaches)
5. [Commercial Data Providers](#commercial-data-providers)
6. [Data Fields & Coverage](#data-fields--coverage)
7. [Integration with Other Data Sources](#integration-with-other-data-sources)
8. [Legal & Compliance](#legal--compliance)
9. [Recommended Workflows](#recommended-workflows)

---

## Overview

### What is NMPA?

**National Medical Products Administration (NMPA)** - 国家药品监督管理局

**Formerly Known As:**
- CFDA (China Food and Drug Administration)
- SFDA (State Food and Drug Administration)

**Responsibilities:**
- Approval and regulation of all pharmaceutical products in China
- Marketing authorization for drugs, medical devices, and cosmetics
- Post-market surveillance and safety monitoring
- Good Manufacturing Practice (GMP) certification

**Key Statistics (2024):**
- **228 New Drug Applications (NDAs)** approved
  - 123 (54%) chemical drugs
  - 93 (41%) therapeutic biological products
  - 12 (5%) traditional Chinese medicines
- **46 Class 1/1.1 Innovative Drugs** approved (record high)
  - 39 domestically developed
  - 7 imported
- **Oncology drugs** comprised 50% of innovative approvals

---

## Official NMPA Databases

### 1. NMPA Data Query Portal (Primary Database)

**Chinese Interface:**
- **URL:** https://www.nmpa.gov.cn/datasearch/home-index.html
- **Name:** 国家药品监督管理局数据查询 (NMPA Data Query)
- **Coverage:** All approved drugs, medical devices, and cosmetics

**English Interface:**
- **URL:** https://english.nmpa.gov.cn/database.html
- **Coverage:** Limited English content (primarily links to Chinese databases)

**Drug-Specific Query:**
- **URL:** https://www.nmpa.gov.cn/yaopin/index.html
- **Name:** 药品查询 (Drug Query)

---

### 2. Database Coverage

**Types of Registrations Available:**

| **Category** | **Description** | **Registration Number Format** |
|-------------|-----------------|-------------------------------|
| Domestic Drugs | Drugs manufactured in China | 国药准字H/Z/S + 8 digits |
| Imported Drugs | Drugs manufactured outside China | 国药准字J + 8 digits |
| Traditional Chinese Medicine (TCM) | TCM products | 国药准字Z + 8 digits |
| Biological Products | Vaccines, blood products, etc. | 国药准字S + 8 digits |

**Registration Number Prefixes:**
- **H** (化) - Chemical drugs (化学药品)
- **Z** (中) - Traditional Chinese Medicine (中药)
- **S** (生) - Biological products (生物制品)
- **J** (进) - Imported drugs (进口药品)

**Example:** 国药准字H20210001
- 国药准字 = National Drug Approval Number
- H = Chemical drug
- 2021 = Year of approval
- 0001 = Sequential number

---

### 3. NMPA Website Structure & Navigation

**Main Portal:** https://www.nmpa.gov.cn/

**Key Sections:**

**A. Drug Information (药品)**
- URL: https://www.nmpa.gov.cn/yaopin/index.html
- Contains: Drug news, policies, approval announcements

**B. Data Search (数据查询)**
- URL: https://www.nmpa.gov.cn/datasearch/home-index.html
- Contains: Searchable databases for approved products

**C. Approval Announcements (批准)**
- Published regularly (weekly/monthly)
- Lists newly approved drugs with approval dates
- Format: PDF documents or HTML tables

---

## CDE (Center for Drug Evaluation) Resources

### Overview

**Center for Drug Evaluation (CDE)** - 国家药品监督管理局药品审评中心

**URL:** https://www.cde.org.cn/

**Role:**
- Technical review of drug applications
- Scientific assessment of safety and efficacy
- Publication of guidelines and technical requirements

---

### CDE Databases

#### 1. Application Receipt Database

**Purpose:** Track all drug applications submitted to NMPA

**Information Available:**
- Application acceptance number (受理号)
- Drug name (Chinese/English)
- Applicant/sponsor name
- Application type (IND, NDA, BLA, ANDA)
- Submission date
- Current status (under review, approved, rejected, withdrawn)

**Access:** Via CDE website (search interface)

**Update Frequency:** Real-time updates as applications are received

---

#### 2. Listed Drug Database (上市药品目录集)

**Purpose:** Catalog of all approved drugs in China

**Information Available:**
- Approval number (批准文号)
- Drug name (generic and brand)
- Dosage form
- Strength
- Manufacturer
- Approval date
- Indication summary

**Format:** Searchable web interface, occasional Excel exports

---

#### 3. Drug Review Reports (药品审评报告)

**Purpose:** Scientific assessment reports for innovative drugs

**Availability:** ⚠️ **Limited - Not all drugs have public reports**

**Content (when available):**
- Pharmacology and toxicology summary
- Clinical trial results summary
- Benefit-risk assessment
- Approval rationale
- Post-market requirements

**Access:** Individual PDF downloads from CDE website

**Coverage:** Primarily Class 1 innovative drugs (many reports remain confidential)

---

#### 4. Reference Listed Drugs (参比制剂目录)

**Purpose:** List of reference drugs for generic drug applications

**URL:** Available via CDE website

**Information:**
- Reference drug name
- Manufacturer
- Specifications
- Indication
- Used for bioequivalence (BE) studies

**Update Frequency:** Updated periodically (quarterly/annually)

---

## Access Methods & Technical Approaches

### A. Web Search Interface (Manual)

**Advantages:**
- ✅ Official and reliable
- ✅ No special tools required
- ✅ Free access

**Disadvantages:**
- ❌ Time-consuming for bulk data
- ❌ No API
- ❌ Limited export functionality
- ❌ Chinese language interface (primarily)

**How to Search:**

```text
1. Go to https://www.nmpa.gov.cn/datasearch/home-index.html
2. Select "药品" (Drugs) category
3. Enter search criteria:
   - Drug name (中文/英文)
   - Approval number (批准文号)
   - Manufacturer (生产企业)
4. Click search (查询)
5. View results and click for details
6. Manually record or screenshot data
```

---

### B. Web Scraping Approach

**Status:** ⚠️ **Very Challenging - Advanced Anti-Bot Protection**

#### Anti-Scraping Mechanisms

The NMPA website employs sophisticated bot protection:

1. **Dynamic Token Generation:**
   - Unique GBK-encoded tokens generated for each page request
   - Tokens embedded in JavaScript (obfuscated)
   - New token required for each pagination

2. **Session Management:**
   - Unique session cookies for each user
   - Session invalidation on suspicious activity
   - Cookie + JavaScript challenge combined

3. **Rate Limiting:**
   - Aggressive rate limiting on repeated requests
   - IP-based throttling
   - CAPTCHA triggered on automated access patterns

4. **JavaScript Rendering:**
   - Heavy client-side rendering
   - Data loaded asynchronously via AJAX
   - DOM manipulation after page load

---

#### Technical Requirements for Scraping

**❌ Simple Requests Library WILL NOT WORK**

```python
# This approach WILL FAIL
import requests
from bs4 import BeautifulSoup

# ❌ Does not work due to JavaScript rendering and anti-bot protection
response = requests.get("https://www.nmpa.gov.cn/datasearch/home-index.html")
soup = BeautifulSoup(response.content, 'html.parser')
# Will not find data - page requires JavaScript execution
```

**✅ Required: Headless Browser with Stealth**

Developers who have successfully scraped NMPA recommend:

1. **Puppeteer (Node.js)** - Chrome DevTools Protocol
2. **Puppeteer Stealth Plugin** - Bypass bot detection
3. **Playwright (Python/Node.js)** - Multi-browser support
4. **Selenium with Stealth** - Alternative to Puppeteer

---

#### Recommended Approach: Puppeteer Stealth

```javascript
// Using Puppeteer with stealth plugin (Node.js)
const puppeteer = require('puppeteer-extra');
const StealthPlugin = require('puppeteer-extra-plugin-stealth');

puppeteer.use(StealthPlugin());

(async () => {
  const browser = await puppeteer.launch({
    headless: true,
    args: [
      '--no-sandbox',
      '--disable-setuid-sandbox',
      '--lang=zh-CN',
      '--disable-blink-features=AutomationControlled'
    ]
  });

  const page = await browser.newPage();

  // Set Chinese locale and timezone
  await page.setExtraHTTPHeaders({
    'Accept-Language': 'zh-CN,zh;q=0.9'
  });

  // Navigate to NMPA search page
  await page.goto('https://www.nmpa.gov.cn/datasearch/home-index.html', {
    waitUntil: 'networkidle2',
    timeout: 60000
  });

  // Wait for page to fully load
  await page.waitForTimeout(5000);

  // Fill search form
  await page.type('#drugName', '阿司匹林'); // Aspirin in Chinese
  await page.click('#searchButton');

  // Wait for results
  await page.waitForSelector('.result-table', { timeout: 30000 });

  // Extract data
  const drugs = await page.evaluate(() => {
    const rows = document.querySelectorAll('.result-table tbody tr');
    const data = [];

    rows.forEach(row => {
      const cols = row.querySelectorAll('td');
      data.push({
        drugName: cols[0]?.innerText || '',
        approvalNumber: cols[1]?.innerText || '',
        manufacturer: cols[2]?.innerText || '',
        approvalDate: cols[3]?.innerText || ''
      });
    });

    return data;
  });

  console.log(drugs);

  await browser.close();
})();
```

**Note:** CSS selectors are illustrative - actual selectors must be determined by inspecting the live NMPA website.

---

#### Alternative: Playwright (Python)

```python
from playwright.sync_api import sync_playwright
import time

def scrape_nmpa_drugs(drug_name):
    with sync_playwright() as p:
        # Launch browser with stealth settings
        browser = p.chromium.launch(
            headless=True,
            args=[
                '--disable-blink-features=AutomationControlled',
                '--lang=zh-CN'
            ]
        )

        context = browser.new_context(
            locale='zh-CN',
            timezone_id='Asia/Shanghai',
            user_agent='Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36'
        )

        page = context.new_page()

        # Navigate to NMPA database
        page.goto('https://www.nmpa.gov.cn/datasearch/home-index.html', wait_until='networkidle')

        # Wait for dynamic content
        time.sleep(5)

        # Perform search (selectors need to be verified)
        page.fill('input[name="drugName"]', drug_name)
        page.click('button#search')

        # Wait for results
        page.wait_for_selector('.result-table', timeout=30000)

        # Extract data
        results = page.query_selector_all('.result-table tbody tr')

        drugs = []
        for row in results:
            cols = row.query_selector_all('td')
            if len(cols) >= 4:
                drugs.append({
                    'name': cols[0].inner_text(),
                    'approval_number': cols[1].inner_text(),
                    'manufacturer': cols[2].inner_text(),
                    'approval_date': cols[3].inner_text()
                })

        browser.close()
        return drugs

# Usage
drug_list = scrape_nmpa_drugs('阿司匹林')
print(drug_list)
```

**Installation:**
```bash
pip install playwright
playwright install chromium
```

---

#### Scraping Best Practices for NMPA

1. **Rate Limiting:**
   - Minimum 5-10 seconds between requests
   - Daily limit: 100-200 queries maximum
   - Use randomized delays

2. **Use Chinese VPN/Proxy:**
   - NMPA may prioritize/allow Chinese IPs
   - Geographic restrictions may apply

3. **Respect robots.txt:**
   ```bash
   curl https://www.nmpa.gov.cn/robots.txt
   ```

4. **Error Handling:**
   - Implement retries with exponential backoff
   - Log failed requests for manual review
   - Save intermediate results frequently

5. **Stealth Configuration:**
   - Disable WebDriver flags
   - Use realistic user agent strings
   - Implement human-like delays
   - Randomize viewport sizes

---

### C. API Access

**Status:** ❌ **No Official Public API**

**Current Situation:**
- NMPA does not provide a RESTful API
- CDE does not offer API access
- No JSON/XML endpoints publicly available
- No developer documentation exists

**Future Outlook:**
- NMPA has not announced plans for public API
- Modernization efforts underway, but timeline unknown
- Industry pressure for API access increasing

---

### D. Bulk Data Downloads

**Status:** ⚠️ **Very Limited**

**Available Downloads:**

1. **CDE Annual Reports:**
   - URL: https://www.cde.org.cn/
   - Format: PDF
   - Content: Summary statistics, not detailed drug lists
   - Example: "2022 Drug Evaluation Report"

2. **Periodic Announcements:**
   - Published weekly/monthly
   - Format: PDF or HTML tables
   - Content: Newly approved drugs in that period
   - Must aggregate manually over time

3. **Reference Listed Drugs:**
   - Occasionally published as Excel/PDF
   - Updated quarterly/annually
   - Available via CDE website

**No comprehensive bulk download of all approved drugs is officially available.**

---

## Commercial Data Providers

### Overview

Given the challenges with accessing NMPA data directly, several commercial providers offer curated, structured databases.

---

### 1. PharmCube (医药魔方)

**Website:** https://global.pharmcube.com/

**Type:** Leading pharmaceutical data intelligence platform in China

**Founded:** 2013, Beijing

**Coverage:**
- All NMPA-approved drugs
- Global drug pipeline data
- Clinical trials data
- Market sales data
- Investment and financing data

---

#### PharmCube Products

**A. NextBiopharm (全球新药数据库)**
- Global new drug development database
- R&D pipeline tracking
- 1,000+ pharmaceutical companies
- Historical approval data

**B. PharmaGO (药渡数据库)**
- Full drug lifecycle coverage
- R&D → Registration → Approval → Market access
- NMPA approval tracking
- Competitive intelligence

**C. TrialiCube (全球临床数据库)**
- Global clinical trials database
- Includes Chinese clinical trials
- Integration with NMPA approval data

**D. PharmaBI (医药BI)**
- Market sales data
- Prescription volume
- Hospital procurement data

---

#### PharmCube API Access

**Availability:** ✅ **Yes - Available**

**Features:**
- RESTful API with customized datasets
- Real-time data feeds
- Bulk data export
- Integration support

**Access:**
- Contact sales team via global.pharmcube.com
- Requires subscription (pricing not public)
- API documentation provided to subscribers
- Technical support available

**Typical Use Cases:**
- Automated data pipelines
- Competitive intelligence dashboards
- Regulatory monitoring systems
- Portfolio analysis tools

**Pricing:** Contact for quote (typically $10,000-$100,000+ per year depending on data scope)

---

### 2. ChemLinked BaiPharm

**Website:** https://baipharm.chemlinked.com/

**Coverage:**
- NMPA drug registrations
- Reference Listed Drugs catalog
- Regulatory updates
- Chinese pharmaceutical regulations

**Products:**
- Reference Listed Drugs Database
- China pharmaceutical regulatory news
- Consulting services

**Access:**
- Subscription-based
- Web interface (searchable)
- API status: Unknown (contact vendor)

---

### 3. Cortellis (Clarivate)

**Website:** https://www.cortellis.com/

**Type:** Global pharmaceutical intelligence platform

**Coverage:**
- Chinese drug approvals (via NMPA)
- Global drug development pipeline
- Clinical trials data
- Regulatory milestones

**API Access:** ✅ **Yes**

**Features:**
- Comprehensive API
- Structured data exports
- Historical data archives
- Integration with global sources

**Pricing:** Enterprise subscription ($50,000-$150,000+ per year)

---

### 4. Citeline (Pharma Intelligence)

**Website:** https://citeline.informa.com/

**Coverage:**
- China regulatory data
- NMPA approvals and pipeline
- Market access data
- Competitive intelligence

**Products:**
- Pharmaprojects (pipeline database)
- Sitetrove (clinical trials)
- Medtrack (regulatory milestones)

**API Access:** ✅ **Yes**

**Pricing:** Enterprise subscription ($30,000-$100,000+ per year)

---

### 5. GlobalData

**Website:** https://www.globaldata.com/

**Coverage:**
- Asian pharmaceutical markets (including China)
- NMPA approvals
- Clinical trials
- Market forecasts

**API Access:** ✅ **Yes (via enterprise license)**

---

### Commercial Provider Comparison

| **Provider** | **API** | **China Focus** | **Price Range** | **Best For** |
|-------------|---------|----------------|----------------|-------------|
| PharmCube | ✅ | ✅✅✅ Very Strong | $$$ | China-specific data |
| ChemLinked BaiPharm | ❓ | ✅✅ Strong | $$ | Regulatory focus |
| Cortellis | ✅ | ✅ Moderate | $$$$ | Global + China |
| Citeline | ✅ | ✅ Moderate | $$$ | Pipeline + approvals |
| GlobalData | ✅ | ✅ Moderate | $$$ | Market intelligence |

**$ = $5K-$20K/year, $$ = $20K-$50K/year, $$$ = $50K-$100K/year, $$$$ = $100K+/year**

---

## Data Fields & Coverage

### Typical Data Fields Available

When accessing NMPA drug registration data (via scraping or commercial providers), the following fields are typically available:

#### Basic Information
- **Approval Number (批准文号):** e.g., 国药准字H20210001
- **Drug Name (Chinese):** 通用名 (generic name)
- **Drug Name (English):** Generic name (if available)
- **Brand Name (商品名):** Trade name
- **Active Ingredient (活性成分):** INN name

#### Registration Details
- **Registration Type:**
  - Domestic (国产)
  - Imported (进口)
- **Drug Classification:**
  - Class 1: Innovative drug
  - Class 2: Modified new drug
  - Class 3: Generic drug
  - Class 5: Imported original drug
- **Approval Date (批准日期):** YYYY-MM-DD
- **Expiry Date (有效期):** Registration validity period

#### Product Specifications
- **Dosage Form (剂型):** Tablet, capsule, injection, etc.
- **Strength (规格):** e.g., 100mg, 500mg/5ml
- **Package Specification (包装规格):** e.g., 10 tablets/box
- **Administration Route (给药途径):** Oral, intravenous, topical, etc.

#### Manufacturer Information
- **Manufacturer Name (生产企业):** Company name (Chinese + English)
- **Manufacturing Site (生产地址):** Factory location
- **Applicant/MAH (上市许可持有人):** Marketing Authorization Holder

#### Clinical Information
- **Indication (适应症):** Approved indications (Chinese text)
- **Therapeutic Category (治疗类别):** Disease area
- **ATC Code (ATC编码):** Anatomical Therapeutic Chemical classification

#### Regulatory Status
- **Current Status (状态):**
  - Valid/Active (有效)
  - Expired (过期)
  - Withdrawn (撤销)
  - Suspended (暂停)
- **GMP Certification (GMP证书):** Manufacturing quality certification

---

### Data Availability Comparison

| **Data Field** | **NMPA Website** | **CDE Website** | **Commercial DBs** |
|---------------|-----------------|-----------------|-------------------|
| Approval Number | ✅ | ✅ | ✅ |
| Drug Name (CN) | ✅ | ✅ | ✅ |
| Drug Name (EN) | ⚠️ Partial | ⚠️ Partial | ✅ |
| Manufacturer | ✅ | ✅ | ✅ |
| Approval Date | ✅ | ✅ | ✅ |
| Dosage Form | ✅ | ✅ | ✅ |
| Strength | ✅ | ✅ | ✅ |
| Indication | ⚠️ Basic | ✅ Detailed | ✅ Detailed |
| Drug Classification | ⚠️ | ✅ | ✅ |
| Review Reports | ❌ | ⚠️ Limited | ⚠️ Some |
| Patent Info | ❌ | ❌ | ✅ (some providers) |
| Pricing Data | ❌ | ❌ | ✅ (some providers) |
| Sales Data | ❌ | ❌ | ✅ (some providers) |

---

## Integration with Other Data Sources

### Combining NMPA Data with Global Sources

**Recommended Integration Strategy:**

```
1. Start with NMPA/CDE data (Chinese approvals)
   ↓
2. Match with ClinicalTrials.gov (global trials)
   ↓
3. Cross-reference with FDA Orange Book (US approvals)
   ↓
4. Add EMA data (EU approvals)
   ↓
5. Enrich with WHO INN database (standard drug names)
   ↓
6. Add patent data (PatentScope, Google Patents)
```

---

### Cross-Registry Matching

**Challenge:** Same drug may have different names/IDs across registries

**Matching Keys:**
1. **INN (International Nonproprietary Name):** Most reliable
2. **CAS Number:** For chemical compounds
3. **Company Name + Drug Name:** Secondary matching
4. **Indication + Mechanism:** Tertiary validation

**Example Python Matching Logic:**

```python
def match_nmpa_to_global(nmpa_drug, fda_database, ema_database):
    """
    Match NMPA drug to FDA and EMA equivalents
    """
    matches = {
        'nmpa': nmpa_drug,
        'fda_match': None,
        'ema_match': None,
        'confidence': 0
    }

    # Priority 1: Match by INN (active ingredient)
    inn = nmpa_drug.get('active_ingredient_en')

    if inn:
        fda_match = fda_database.query(f"active_ingredient == '{inn}'")
        ema_match = ema_database.query(f"active_substance == '{inn}'")

        if not fda_match.empty:
            matches['fda_match'] = fda_match.iloc[0].to_dict()
            matches['confidence'] += 50

        if not ema_match.empty:
            matches['ema_match'] = ema_match.iloc[0].to_dict()
            matches['confidence'] += 50

    # Priority 2: Match by manufacturer + brand name
    if matches['confidence'] < 100:
        manufacturer = nmpa_drug.get('manufacturer')
        brand = nmpa_drug.get('brand_name_en')

        # Additional fuzzy matching logic here...

    return matches
```

---

### Data Enrichment Pipeline

```python
import pandas as pd
import requests
from datetime import datetime

class NMPADataEnricher:
    """
    Enrich NMPA drug data with external sources
    """

    def __init__(self, nmpa_data_source='commercial'):
        self.nmpa_data_source = nmpa_data_source

    def get_nmpa_data(self):
        """
        Retrieve NMPA approved drugs
        Options:
        1. Via commercial API (PharmCube, etc.)
        2. Via scraped data (if available)
        3. Via manual CSV upload
        """
        if self.nmpa_data_source == 'commercial':
            # Example: PharmCube API call
            # API credentials and endpoint would be configured
            return self._fetch_from_pharmcube()
        elif self.nmpa_data_source == 'scraped':
            return pd.read_csv('nmpa_scraped_data.csv')
        elif self.nmpa_data_source == 'manual':
            return pd.read_excel('nmpa_manual_export.xlsx')

    def enrich_with_clinicaltrials_gov(self, nmpa_df):
        """
        Match NMPA drugs with ClinicalTrials.gov
        """
        enriched = []

        for idx, drug in nmpa_df.iterrows():
            inn = drug['active_ingredient_en']

            # Query ClinicalTrials.gov API
            ct_api = f"https://clinicaltrials.gov/api/v2/studies?query.intr={inn}&countTotal=true"
            response = requests.get(ct_api)

            if response.ok:
                ct_data = response.json()
                drug['clinical_trials_count'] = ct_data.get('totalCount', 0)

            enriched.append(drug)

        return pd.DataFrame(enriched)

    def enrich_with_who_inn(self, nmpa_df):
        """
        Standardize drug names using WHO INN database
        """
        # Implementation would query WHO INN API or database
        pass

    def enrich_with_patents(self, nmpa_df):
        """
        Add patent information from Google Patents API
        """
        # Implementation would query patent databases
        pass

    def full_enrichment_pipeline(self):
        """
        Complete data enrichment workflow
        """
        # Step 1: Get NMPA data
        nmpa_data = self.get_nmpa_data()

        # Step 2: Enrich with ClinicalTrials.gov
        nmpa_data = self.enrich_with_clinicaltrials_gov(nmpa_data)

        # Step 3: Standardize with WHO INN
        nmpa_data = self.enrich_with_who_inn(nmpa_data)

        # Step 4: Add patent data
        nmpa_data = self.enrich_with_patents(nmpa_data)

        # Step 5: Export enriched data
        nmpa_data.to_csv(f'nmpa_enriched_{datetime.now().strftime("%Y%m%d")}.csv', index=False)

        return nmpa_data

# Usage
enricher = NMPADataEnricher(nmpa_data_source='commercial')
enriched_data = enricher.full_enrichment_pipeline()
```

---

## Legal & Compliance

### Terms of Service

**NMPA Website:**
- No explicit "Terms of Service" for data scraping
- Automated access may be prohibited under general website terms
- Rate limiting suggests automated access is discouraged

**Recommendations:**
1. **For Research:** Small-scale scraping may be tolerated with proper rate limiting
2. **For Commercial Use:** Contact NMPA for permission or use licensed commercial data
3. **Attribution:** Cite NMPA as data source in publications

---

### Data Reuse & Copyright

**Copyright Status:**
- NMPA data is government information (public domain in principle)
- However, database compilation may have protection
- Commercial redistribution may require permission

**Best Practices:**
- Cite source: "Data from NMPA (www.nmpa.gov.cn)"
- Do not claim ownership of NMPA data
- Do not commercialize raw NMPA data without permission
- Value-added analysis and insights are typically acceptable

---

### Ethical Considerations

**Responsible Data Collection:**
1. **Respect Server Load:** Implement aggressive rate limiting
2. **No DDoS:** Avoid overwhelming NMPA servers
3. **Transparency:** Identify scraper with user-agent
4. **Local Caching:** Store data locally to minimize repeated requests

**Example Responsible User-Agent:**
```python
headers = {
    'User-Agent': 'Academic Research Bot (contact: researcher@university.edu)'
}
```

---

### Commercial Data Provider Compliance

**When Using Commercial APIs:**
- ✅ Fully licensed and legal
- ✅ Terms of service clearly defined
- ✅ No scraping liability
- ⚠️ Redistribution typically prohibited
- ⚠️ Check specific license terms

---

## Recommended Workflows

### Workflow 1: Academic Research (Limited Budget)

**Goal:** Collect data for publication or thesis

**Approach:**
1. **Start with Manual Collection** for initial exploration
   - Use NMPA website for specific drug queries
   - Download CDE annual reports for statistics

2. **Targeted Scraping** for specific datasets (if needed)
   - Use Playwright/Puppeteer for small-scale extraction
   - Limit to 50-100 drugs maximum
   - Implement 10-second delays between requests

3. **Cross-Reference** with WHO ICTRP and ClinicalTrials.gov
   - Free access to global trial data
   - Helps validate Chinese drug approvals

4. **Citation:** Properly cite NMPA as source

**Tools:** Python + Playwright, Excel, manual data entry

**Cost:** Free (time-intensive)

---

### Workflow 2: Pharmaceutical Company (Medium Budget)

**Goal:** Competitive intelligence and portfolio monitoring

**Approach:**
1. **Subscribe to PharmCube or ChemLinked**
   - Get structured, reliable data via API
   - Cost: $10,000-$50,000/year

2. **Automated Data Pipeline**
   - API → Database → Analytics dashboard
   - Weekly/daily updates

3. **Integration** with internal systems
   - Combine with FDA/EMA data
   - Track competitors' approvals

4. **Custom Analysis**
   - Market share calculations
   - Approval trend analysis
   - Portfolio gap identification

**Tools:** PharmCube API, SQL database, Tableau/PowerBI

**Cost:** $10,000-$50,000/year + development time

---

### Workflow 3: Investment Firm (High Budget)

**Goal:** Comprehensive pharmaceutical market intelligence

**Approach:**
1. **Multiple Commercial Subscriptions**
   - Cortellis + Citeline + PharmCube
   - Coverage: China + Global pipeline
   - Cost: $100,000-$300,000/year

2. **Real-Time Monitoring**
   - Automated alerts for new NMPA approvals
   - Track target companies and indications

3. **Advanced Analytics**
   - Machine learning for approval predictions
   - Patent landscape analysis
   - Market sizing and forecasting

4. **Dedicated Data Team**
   - Data engineers + analysts
   - Custom tools and dashboards

**Tools:** Enterprise APIs, AWS/Azure cloud infrastructure, ML platforms

**Cost:** $100,000-$500,000/year (subscriptions + personnel)

---

## Technical Stack Recommendations

### For Web Scraping (If Necessary)

```bash
# Node.js stack
npm install puppeteer-extra
npm install puppeteer-extra-plugin-stealth
npm install puppeteer

# Python stack
pip install playwright
pip install beautifulsoup4
pip install pandas
pip install requests
```

### Docker Setup for Scraping

```dockerfile
FROM node:18

# Install Puppeteer dependencies
RUN apt-get update && apt-get install -y \
    chromium \
    fonts-liberation \
    libnss3 \
    libatk-bridge2.0-0 \
    libgtk-3-0 \
    && rm -rf /var/lib/apt/lists/*

# Install Node.js dependencies
WORKDIR /app
COPY package.json .
RUN npm install

# Set Puppeteer to use installed Chromium
ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium

COPY . .

CMD ["node", "nmpa_scraper.js"]
```

---

## Quick Reference Summary

| **Aspect** | **NMPA Official** | **CDE** | **Commercial (PharmCube)** |
|-----------|------------------|---------|---------------------------|
| **URL** | nmpa.gov.cn/datasearch | cde.org.cn | pharmcube.com |
| **API** | ❌ No | ❌ No | ✅ Yes |
| **Bulk Download** | ❌ No | ⚠️ Partial | ✅ Yes |
| **Web Scraping** | ⚠️ Very hard | ⚠️ Hard | N/A (API available) |
| **Cost** | Free | Free | $$$ Subscription |
| **English Support** | ⚠️ Limited | ⚠️ Limited | ✅ Good |
| **Data Freshness** | ✅ Real-time | ✅ Real-time | ✅ Daily updates |
| **Coverage** | Complete | Complete | Complete + enriched |
| **Reliability** | ✅ Official source | ✅ Official source | ✅ High (licensed) |
| **Best For** | Manual queries | Detailed reviews | Automated pipelines |

---

## Support & Contacts

**NMPA:**
- Website: https://www.nmpa.gov.cn/
- English: https://english.nmpa.gov.cn/
- Email: Contact form on website
- Phone: +86 10-88330800

**CDE:**
- Website: https://www.cde.org.cn/
- Email: cde@nmpa.gov.cn
- Phone: +86 10-68579211

**PharmCube:**
- Website: https://global.pharmcube.com/
- Email: Available via website contact form
- Phone: Provided to subscribers

---

## Key Insights & Recommendations

### Summary of Access Options

1. **For Quick Lookups:** Use NMPA website directly (free, manual)
2. **For Academic Research:** Limited scraping + manual collection (free, time-intensive)
3. **For Commercial Use:** Subscribe to PharmCube or similar (paid, reliable, API)
4. **For Enterprise Intelligence:** Multiple commercial platforms + custom development (expensive, comprehensive)

---

### Critical Challenges

1. ❌ **No Official API** - Major barrier to automated access
2. ⚠️ **Heavy Anti-Scraping** - Technical challenges for DIY approaches
3. ⚠️ **Language Barrier** - Primarily Chinese interface
4. ⚠️ **Limited Bulk Exports** - No comprehensive database dump
5. ⚠️ **Variable Data Completeness** - Not all fields available for all drugs

---

### Future Outlook

**Likely Improvements:**
- NMPA modernization initiatives ongoing
- Potential for public API in future (timeline unknown)
- Increased English language support
- Better integration with global registries

**Industry Trends:**
- Growing demand for Chinese market intelligence
- More commercial providers entering space
- Improved data standardization (IDMP alignment)

---

## References & Further Reading

**Official Sources:**
- NMPA: https://www.nmpa.gov.cn/
- CDE: https://www.cde.org.cn/
- NMPA English: https://english.nmpa.gov.cn/

**Research Papers:**
- "New drugs approved by the NMPA in 2024" (Nature Reviews Drug Discovery)
- "Approvals by the China NMPA in 2024" (Nature)
- "Innovative Drugs Approved in China After Registration Classification Reform" (Clinical Pharmacology & Therapeutics)

**Commercial Platforms:**
- PharmCube: https://global.pharmcube.com/
- ChemLinked: https://baipharm.chemlinked.com/
- Cortellis: https://www.cortellis.com/

---

**Last Updated:** December 2024

**Status:** Active (NMPA and CDE databases operational)

---

**Questions or need help accessing NMPA drug registration data?** Given the technical complexity, commercial APIs are strongly recommended for systematic data collection. For academic use cases, targeted manual collection combined with global database cross-referencing may be sufficient.
