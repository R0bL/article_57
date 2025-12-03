# China Clinical Trials Data Access Guide

## Table of Contents
1. [Overview of Chinese Clinical Trial Registries](#overview-of-chinese-clinical-trial-registries)
2. [Drug Clinical Trial Registry (chinadrugtrials.org.cn)](#drug-clinical-trial-registry-chinadrugtrialorgcn)
3. [Chinese Clinical Trial Registry (ChiCTR)](#chinese-clinical-trial-registry-chictr)
4. [Access Methods & Technical Approaches](#access-methods--technical-approaches)
5. [Data Integration](#data-integration)
6. [Legal & Compliance Considerations](#legal--compliance-considerations)

---

## Overview of Chinese Clinical Trial Registries

China operates **two primary clinical trial registries**, each serving different regulatory purposes:

| **Registry** | **URL** | **Purpose** | **Regulatory Body** |
|-------------|---------|------------|-------------------|
| Drug Clinical Trial Registry | chinadrugtrials.org.cn | All drug clinical trials (NMPA requirement) | NMPA/CDE |
| Chinese Clinical Trial Registry (ChiCTR) | chictr.org.cn | WHO Primary Registry, broader trials | Chinese Clinical Trial Registry |

---

## Drug Clinical Trial Registry (chinadrugtrials.org.cn)

### Overview

**Official Name:** Drug Clinical Trial Registration and Information Disclosure Platform (药物临床试验登记与信息公示平台)

**Managed By:** Center for Drug Evaluation (CDE), National Medical Products Administration (NMPA)

**Established:** 2012

**Coverage:**
- All drug clinical trials conducted in China
- Bioequivalence (BE) trials
- Pharmacokinetic (PK) studies
- Phase I, II, III, and IV trials
- Required for all NMPA drug submissions

### Website Structure

**Main Portal:** http://www.chinadrugtrials.org.cn/

**Key URLs:**
- **Search Portal:** http://www.chinadrugtrials.org.cn/clinicaltrials.searchlist.dhtml
- **Registration:** http://www.chinadrugtrials.org.cn/clinicaltrials.register.dhtml
- **Trial Details:** Pattern: `http://www.chinadrugtrials.org.cn/clinicaltrials.details.dhtml?id={trial_id}`

**Language:** Primarily Chinese (limited English availability)

---

## Access Methods & Technical Approaches

### A. Web Search Interface

**URL:** http://www.chinadrugtrials.org.cn/clinicaltrials.searchlist.dhtml

**Search Parameters:**
- Trial registration number (CTR number format: CTRYYYYnnnnn)
- Drug name (Chinese or English)
- Sponsor/company name
- Principal investigator
- Trial phase
- Disease/indication
- Registration date range

**Output Format:**
- HTML tables with search results
- Individual trial detail pages
- No native CSV/Excel export functionality

**Access Limitations:**
- ⚠️ **Geographic Restrictions:** May block non-China IP addresses (403 Forbidden errors common)
- ⚠️ **Rate Limiting:** Aggressive rate limiting on automated requests
- ⚠️ **CAPTCHA:** May implement CAPTCHA for repeated access
- ⚠️ **User-Agent Restrictions:** Blocks common scraping user agents

---

### B. Web Scraping Approach

**Status:** ⚠️ **Possible but challenging**

**Known Tools:**
- **GitHub Repository:** `luyang93/clinical-trials-scrapy`
  - **URL:** https://github.com/luyang93/clinical-trials-scrapy
  - **Technology:** Python + Scrapy framework
  - **Status:** Archived (last updated June 2020) - may need updates
  - **Coverage:** Both chinadrugtrials.org.cn and chictr.org.cn

**Technical Requirements:**

```python
# Example scraping approach (conceptual)
import scrapy
from scrapy.selector import Selector
import time

class ChinaDrugTrialsSpider(scrapy.Spider):
    name = "chinadrugtrials"
    allowed_domains = ["chinadrugtrials.org.cn"]
    start_urls = ["http://www.chinadrugtrials.org.cn/clinicaltrials.searchlist.dhtml"]

    # Custom settings to avoid blocking
    custom_settings = {
        'DOWNLOAD_DELAY': 3,  # 3 seconds between requests
        'CONCURRENT_REQUESTS': 1,
        'USER_AGENT': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36',
        'COOKIES_ENABLED': True,
        'RETRY_TIMES': 3,
    }

    def parse(self, response):
        # Extract trial listing
        trials = response.css('table.trial-list tr')

        for trial in trials:
            trial_id = trial.css('td.trial-id::text').get()
            trial_url = f"http://www.chinadrugtrials.org.cn/clinicaltrials.details.dhtml?id={trial_id}"

            yield scrapy.Request(trial_url, callback=self.parse_trial)

    def parse_trial(self, response):
        # Extract trial details
        yield {
            'registration_number': response.css('.reg-number::text').get(),
            'drug_name': response.css('.drug-name::text').get(),
            'sponsor': response.css('.sponsor::text').get(),
            'phase': response.css('.phase::text').get(),
            'indication': response.css('.indication::text').get(),
            'start_date': response.css('.start-date::text').get(),
            'status': response.css('.status::text').get(),
        }
```

**Challenges:**
1. **IP Blocking:** Use Chinese VPN or proxy servers
2. **Dynamic Content:** May require Selenium/Playwright for JavaScript-rendered content
3. **CAPTCHA:** Manual intervention or CAPTCHA-solving services needed
4. **Rate Limiting:** Implement aggressive delays (3-5 seconds between requests)
5. **HTML Structure Changes:** Selectors may break with site updates
6. **Character Encoding:** Must handle GB2312/UTF-8 Chinese characters

**Recommended Python Stack:**
```bash
# Required libraries
pip install scrapy
pip install selenium
pip install beautifulsoup4
pip install requests
pip install lxml
pip install pandas
```

**Using Selenium for JavaScript Content:**
```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.chrome.options import Options
import time

# Setup Chrome with Chinese locale
chrome_options = Options()
chrome_options.add_argument('--lang=zh-CN')
chrome_options.add_argument('--disable-blink-features=AutomationControlled')
chrome_options.add_experimental_option("excludeSwitches", ["enable-automation"])

driver = webdriver.Chrome(options=chrome_options)

# Access search page
driver.get("http://www.chinadrugtrials.org.cn/clinicaltrials.searchlist.dhtml")
time.sleep(3)

# Perform search
search_box = driver.find_element(By.ID, "search-input")
search_box.send_keys("肿瘤")  # Search for "tumor" trials
search_box.submit()

time.sleep(5)

# Extract results
results = driver.find_elements(By.CSS_SELECTOR, "table.results tr")
for result in results:
    trial_id = result.find_element(By.CSS_SELECTOR, "td:nth-child(1)").text
    drug_name = result.find_element(By.CSS_SELECTOR, "td:nth-child(2)").text
    print(f"Trial: {trial_id} - Drug: {drug_name}")

driver.quit()
```

---

### C. API Access

**Status:** ❌ **No Official Public API**

**Current Situation:**
- No documented RESTful API
- No JSON/XML endpoints publicly available
- No API documentation on the website
- NMPA/CDE has not released API access plans

**Workarounds:**
1. **Inspect Network Traffic:** Monitor browser DevTools to find internal API calls
2. **Reverse Engineering:** Some trial detail pages may load data via AJAX
3. **Contact CDE:** Request official data access for research purposes

**Potential Hidden API Endpoints (unverified):**
```bash
# These are speculative - actual endpoints unknown
# Inspect browser network traffic to find real endpoints

# Example search endpoint (hypothetical)
curl -X POST "http://www.chinadrugtrials.org.cn/api/search" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "肿瘤", "phase": "III"}'

# Example trial detail endpoint (hypothetical)
curl "http://www.chinadrugtrials.org.cn/api/trial/CTR20230001"
```

---

### D. Bulk Data Download

**Status:** ❌ **Not Available**

**Current Options:**
- No CSV/Excel bulk export
- No database dumps
- No FTP/data portal
- Must scrape or manually download individual trials

---

## Chinese Clinical Trial Registry (ChiCTR)

### Overview

**URL:** http://www.chictr.org.cn/

**Type:** WHO Primary Registry (part of International Clinical Trials Registry Platform - ICTRP)

**Coverage:**
- Medical devices
- Traditional Chinese Medicine (TCM) trials
- Non-drug interventions
- International trials in China
- Broader scope than chinadrugtrials.org.cn

**Key Differences from chinadrugtrials.org.cn:**

| **Feature** | **chinadrugtrials.org.cn** | **chictr.org.cn** |
|------------|---------------------------|------------------|
| Focus | Drug trials only (NMPA) | All intervention types |
| Requirement | Mandatory for NMPA | WHO registry standard |
| Registration | CTR numbers | ChiCTR numbers |
| English Support | Limited | Better English interface |
| API | ❌ No | ❌ No |

### Access Methods for ChiCTR

**Web Search:**
- URL: http://www.chictr.org.cn/searchprojen.aspx
- English interface available
- Better accessibility for international users

**Data Fields Available:**
- Registration number (ChiCTRYYYYnnnnn format)
- Trial title (Chinese + English)
- Principal investigator
- Sponsor
- Phase
- Recruitment status
- Study design
- Primary/secondary endpoints
- Ethics approval information

**Scraping ChiCTR:**
```python
# Example ChiCTR scraper
import requests
from bs4 import BeautifulSoup

def search_chictr(keyword):
    search_url = "http://www.chictr.org.cn/searchprojen.aspx"

    data = {
        'keywords': keyword,
        'btn-submit': 'Search'
    }

    response = requests.post(search_url, data=data)
    soup = BeautifulSoup(response.content, 'html.parser')

    results = soup.find_all('table', class_='search-results')

    trials = []
    for result in results:
        trial = {
            'registration_number': result.find('td', class_='reg-no').text,
            'title': result.find('td', class_='title').text,
            'phase': result.find('td', class_='phase').text,
        }
        trials.append(trial)

    return trials

# Search example
trials = search_chictr("cancer")
print(f"Found {len(trials)} trials")
```

---

## Data Integration

### Integrating with WHO ICTRP

**WHO ICTRP Portal:** https://www.who.int/tools/clinical-trials-registry-platform/the-ictrp-search-portal

**Coverage:** Aggregates data from ChiCTR (not chinadrugtrials.org.cn)

**Access:**
- Web search interface
- Weekly XML data exports
- ICTRP API (limited access)

**Advantage:**
- Standardized data format
- Includes Chinese trials from ChiCTR
- English translations available

**Example ICTRP Search for Chinese Trials:**
```bash
# Download ICTRP weekly export
wget https://www.who.int/ictrp/data/weekly/en/

# Filter for ChiCTR trials
grep "ChiCTR" ICTRP-Results.xml > chinese_trials.xml
```

---

### Cross-Registry Data Matching

**Challenge:** Same trial may be registered in multiple registries

**Common Scenarios:**
- International trial: Registered in both ClinicalTrials.gov and chinadrugtrials.org.cn
- Chinese trial: Registered in both ChiCTR and chinadrugtrials.org.cn

**Matching Strategy:**
```python
def match_trials(ctgov_id, chinese_registries):
    """
    Match trials across registries using:
    1. Sponsor name
    2. Drug name
    3. Principal investigator
    4. Study start date
    5. NCT number (if listed in Chinese registry)
    """

    # Query ClinicalTrials.gov
    ctgov_data = query_clinicaltrials_gov(ctgov_id)

    # Search Chinese registries
    potential_matches = []

    # Check chinadrugtrials.org.cn
    ctr_matches = search_chinadrugtrials(
        sponsor=ctgov_data['sponsor'],
        drug_name=ctgov_data['intervention']
    )

    # Check ChiCTR
    chictr_matches = search_chictr(
        sponsor=ctgov_data['sponsor'],
        title_keywords=ctgov_data['title']
    )

    return {
        'ctgov': ctgov_data,
        'chinadrugtrials_matches': ctr_matches,
        'chictr_matches': chictr_matches
    }
```

---

### Complete Pipeline Example

```python
import pandas as pd
import requests
from bs4 import BeautifulSoup
import time

class ChineseClinicalTrialsCollector:
    """
    Comprehensive collector for Chinese clinical trials data
    """

    def __init__(self):
        self.chinadrugtrials_base = "http://www.chinadrugtrials.org.cn"
        self.chictr_base = "http://www.chictr.org.cn"
        self.session = requests.Session()
        self.session.headers.update({
            'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
        })

    def search_chinadrugtrials(self, keyword, max_results=100):
        """
        Search chinadrugtrials.org.cn
        NOTE: May require VPN and anti-blocking measures
        """
        trials = []

        search_url = f"{self.chinadrugtrials_base}/clinicaltrials.searchlist.dhtml"

        try:
            response = self.session.post(search_url, data={'keyword': keyword})
            time.sleep(3)  # Rate limiting

            soup = BeautifulSoup(response.content, 'html.parser')
            # Parse results (actual selectors need verification)

        except Exception as e:
            print(f"Error accessing chinadrugtrials.org.cn: {e}")

        return trials

    def search_chictr(self, keyword, max_results=100):
        """
        Search chictr.org.cn
        More accessible for international users
        """
        trials = []

        search_url = f"{self.chictr_base}/searchprojen.aspx"

        try:
            response = self.session.post(search_url, data={'keywords': keyword})
            time.sleep(2)

            soup = BeautifulSoup(response.content, 'html.parser')
            # Parse results

        except Exception as e:
            print(f"Error accessing ChiCTR: {e}")

        return trials

    def get_trial_details(self, trial_id, registry='chinadrugtrials'):
        """
        Get detailed information for a specific trial
        """
        if registry == 'chinadrugtrials':
            detail_url = f"{self.chinadrugtrials_base}/clinicaltrials.details.dhtml?id={trial_id}"
        elif registry == 'chictr':
            detail_url = f"{self.chictr_base}/showprojen.aspx?proj={trial_id}"

        try:
            response = self.session.get(detail_url)
            time.sleep(2)

            # Parse details
            return self._parse_trial_details(response.content, registry)

        except Exception as e:
            print(f"Error fetching trial {trial_id}: {e}")
            return None

    def _parse_trial_details(self, html_content, registry):
        """
        Parse trial detail page
        """
        soup = BeautifulSoup(html_content, 'html.parser')

        # Extract fields (selectors need verification)
        trial_data = {
            'registration_number': '',
            'drug_name': '',
            'sponsor': '',
            'phase': '',
            'indication': '',
            'status': '',
            'start_date': '',
            'principal_investigator': '',
            'registry': registry
        }

        return trial_data

    def collect_all(self, keywords, output_file='chinese_trials.csv'):
        """
        Collect trials from both registries and save to CSV
        """
        all_trials = []

        for keyword in keywords:
            print(f"Searching for: {keyword}")

            # Search both registries
            chinadrugtrials_results = self.search_chinadrugtrials(keyword)
            chictr_results = self.search_chictr(keyword)

            all_trials.extend(chinadrugtrials_results)
            all_trials.extend(chictr_results)

            time.sleep(5)  # Delay between keywords

        # Convert to DataFrame
        df = pd.DataFrame(all_trials)
        df.to_csv(output_file, index=False, encoding='utf-8-sig')

        print(f"Collected {len(all_trials)} trials")
        print(f"Saved to {output_file}")

        return df

# Usage example
collector = ChineseClinicalTrialsCollector()

keywords = ['肿瘤', '糖尿病', '高血压']  # tumor, diabetes, hypertension
df_trials = collector.collect_all(keywords)

print(df_trials.head())
```

---

## Legal & Compliance Considerations

### Terms of Service

**chinadrugtrials.org.cn:**
- Review: http://www.chinadrugtrials.org.cn/statement.dhtml (if available)
- ⚠️ **Restriction:** Automated access may violate terms of service
- ⚠️ **Copyright:** Data may be copyrighted by NMPA/CDE
- ⚠️ **Attribution:** Proper citation required if data is used in publications

**ChiCTR:**
- More permissive for research use
- Part of WHO ICTRP network (follows international standards)
- Attribution required

### robots.txt Compliance

**Check robots.txt:**
```bash
# Check chinadrugtrials.org.cn
curl http://www.chinadrugtrials.org.cn/robots.txt

# Check ChiCTR
curl http://www.chictr.org.cn/robots.txt
```

**Typical robots.txt restrictions:**
- Disallow aggressive crawling
- Respect crawl delays
- Exclude admin paths

### Rate Limiting Best Practices

**Recommended Limits:**
- **chinadrugtrials.org.cn:** 1 request every 3-5 seconds
- **ChiCTR:** 1 request every 2-3 seconds
- **Daily cap:** Limit to 500-1000 pages per day
- **User-Agent:** Use identifiable, non-malicious user agent

**Example rate limiter:**
```python
import time
from datetime import datetime, timedelta

class RateLimiter:
    def __init__(self, requests_per_minute=20):
        self.requests_per_minute = requests_per_minute
        self.min_interval = 60.0 / requests_per_minute
        self.last_request_time = None

    def wait_if_needed(self):
        if self.last_request_time is not None:
            elapsed = time.time() - self.last_request_time
            if elapsed < self.min_interval:
                time.sleep(self.min_interval - elapsed)

        self.last_request_time = time.time()

# Usage
limiter = RateLimiter(requests_per_minute=20)

for trial_id in trial_ids:
    limiter.wait_if_needed()
    fetch_trial_details(trial_id)
```

### Data Privacy

**Considerations:**
- Clinical trial data is typically public information
- Patient-level data is never disclosed in registries
- Principal investigator names are public
- Sponsor/company information is public

**Ethical Use:**
- Use data for legitimate research purposes
- Cite sources appropriately
- Do not republish data commercially without permission
- Respect intellectual property rights

---

## Alternative Access Methods

### 1. Direct Contact with NMPA/CDE

**For Researchers:**
- Email: cde@nmpa.gov.cn
- Request bulk data access for academic research
- May require institutional affiliation
- Response time: Variable (weeks to months)

**Information Needed:**
- Research purpose
- Institutional affiliation
- Data fields required
- Publication plans

---

### 2. Commercial Data Providers

Several pharmaceutical intelligence companies provide curated Chinese clinical trial data:

**Cortellis (Clarivate):**
- URL: https://www.cortellis.com/
- Coverage: Includes Chinese clinical trials
- Cost: Subscription-based (expensive)
- Features: Structured data, analytics, API access

**Citeline (Pharma Intelligence):**
- URL: https://citeline.informa.com/
- Coverage: Chinese regulatory and clinical trial data
- Cost: Subscription-based

**GlobalData:**
- URL: https://www.globaldata.com/
- Coverage: Asian clinical trials including China
- Cost: Subscription-based

---

### 3. WHO ICTRP (for ChiCTR Data)

**URL:** https://www.who.int/clinical-trials-registry-platform

**Access:**
- Web search: Free
- Weekly XML exports: Free (registration required)
- Includes ChiCTR data (not chinadrugtrials.org.cn)

**Download Weekly Data:**
```bash
# Register at WHO ICTRP and get access credentials
wget --user=your_username --password=your_password \
  https://www.who.int/ictrp/data/weekly/ICTRP-Results.xml

# Extract Chinese trials
grep "ChiCTR" ICTRP-Results.xml > chinese_trials.xml
```

---

## Data Refresh Frequencies

| **Source** | **Update Frequency** | **Access Method** | **Reliability** |
|-----------|---------------------|------------------|----------------|
| chinadrugtrials.org.cn | Real-time | Web scraping | ⚠️ Unstable access |
| ChiCTR | Real-time | Web scraping | ⚠️ Moderate access |
| WHO ICTRP (ChiCTR) | Weekly | XML download | ✅ Stable |
| Commercial providers | Daily/weekly | API | ✅ Stable (paid) |

---

## Recommended Workflow

### For Academic Research

1. **Start with WHO ICTRP** (for ChiCTR data - stable, free)
2. **Supplement with targeted scraping** of chinadrugtrials.org.cn for NMPA-specific trials
3. **Use VPN** with Chinese IP for reliable access
4. **Implement robust error handling** for access failures
5. **Cache data locally** to minimize repeated requests
6. **Document data collection date** for reproducibility

### For Commercial Intelligence

1. **Consider commercial providers** (Cortellis, Citeline) for stable API access
2. **Budget for subscriptions** ($10,000-$50,000+ per year)
3. **Benefit:** Structured data, historical archives, analytics

### For Real-Time Monitoring

1. **Set up automated scraper** with rate limiting
2. **Use cloud VPS** with Chinese IP address
3. **Monitor daily** for new registrations
4. **Implement alerting** for specific keywords/sponsors
5. **Backup data regularly**

---

## Technical Stack Recommendations

### Python Scraping Stack

```bash
# Core libraries
pip install scrapy
pip install selenium
pip install beautifulsoup4
pip install lxml
pip install requests
pip install pandas

# Chinese language support
pip install jieba  # Chinese text segmentation
pip install cn2an  # Chinese number conversion

# Anti-blocking
pip install fake-useragent
pip install requests-html  # JavaScript rendering
```

### Docker Setup for Scraping

```dockerfile
FROM python:3.9

# Install Chrome for Selenium
RUN wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | apt-key add -
RUN echo "deb http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google.list
RUN apt-get update && apt-get install -y google-chrome-stable

# Install ChromeDriver
RUN wget -O /tmp/chromedriver.zip https://chromedriver.storage.googleapis.com/LATEST_RELEASE/chromedriver_linux64.zip
RUN unzip /tmp/chromedriver.zip -d /usr/local/bin/

# Install Python dependencies
COPY requirements.txt .
RUN pip install -r requirements.txt

WORKDIR /app
COPY . .

CMD ["python", "scraper.py"]
```

---

## Known Issues & Limitations

### Access Challenges

1. **Geographic Blocking:**
   - Solution: Use Chinese VPN or proxy
   - Cost: $5-20/month for VPN service

2. **Rate Limiting:**
   - Solution: Aggressive delays (3-5 seconds)
   - Impact: Slow data collection (50-100 trials/hour)

3. **No API:**
   - Solution: Web scraping only
   - Risk: Code breaks when site structure changes

4. **CAPTCHA:**
   - Solution: Manual intervention or CAPTCHA services
   - Cost: $2-5 per 1000 CAPTCHAs

5. **Language Barrier:**
   - Solution: Chinese language processing libraries
   - Challenge: Translation quality varies

### Data Quality Issues

1. **Incomplete Records:** Some trials have missing fields
2. **Language Mixing:** Chinese and English mixed in same fields
3. **Inconsistent Formats:** Date formats, drug names vary
4. **Duplicate Entries:** Same trial in multiple registries
5. **Delayed Updates:** Trial status may not be current

---

## Future Outlook

### Planned Improvements (Speculative)

**NMPA Modernization:**
- Possible API development (timeline unknown)
- Enhanced English language support
- Integration with WHO ICTRP
- Bulk data exports

**ChiCTR:**
- Already part of WHO ICTRP
- Improving English interface
- May add API in future

**International Coordination:**
- China increasing participation in international registries
- More trials dual-registered (ClinicalTrials.gov + Chinese registries)

---

## Support & Documentation

**Official Contacts:**

**NMPA/CDE (chinadrugtrials.org.cn):**
- Email: cde@nmpa.gov.cn
- Phone: +86 10-68579211
- Address: No. 26 Xuanwumen West Street, Beijing 100053, China

**ChiCTR:**
- Email: chictr@vip.163.com
- Website: http://www.chictr.org.cn/enindex.aspx

**WHO ICTRP Support:**
- Website: https://www.who.int/clinical-trials-registry-platform
- For ChiCTR data access via ICTRP

---

## References & Further Reading

**Official Documentation:**
- NMPA website: https://www.nmpa.gov.cn/
- CDE website: https://www.cde.org.cn/
- ChiCTR: http://www.chictr.org.cn/

**Research Papers:**
- "Chinese Clinical Trial Registry 13-year data collection and analysis" (Frontiers in Medicine, 2023)
- "Re-analysis of the current status of clinical trial registration in China" (PMC, 2024)

**Tools & Resources:**
- GitHub: luyang93/clinical-trials-scrapy
- WHO ICTRP: https://www.who.int/ictrp/

---

## Quick Reference Summary

| **Aspect** | **chinadrugtrials.org.cn** | **ChiCTR (chictr.org.cn)** |
|-----------|---------------------------|---------------------------|
| **API** | ❌ No | ❌ No |
| **Bulk Download** | ❌ No | ❌ No |
| **Web Scraping** | ⚠️ Difficult (blocking) | ⚠️ Moderate (better access) |
| **English Support** | ⚠️ Limited | ✅ Better |
| **WHO ICTRP** | ❌ Not included | ✅ Included |
| **Access from Outside China** | ⚠️ Often blocked | ⚠️ Usually accessible |
| **Update Frequency** | Real-time | Real-time |
| **Coverage** | NMPA drug trials only | All intervention types |
| **Best Access Method** | VPN + web scraping | WHO ICTRP + web scraping |

---

**Last Updated:** December 2024

**Status:** Active (chinadrugtrials.org.cn and ChiCTR both operational)

---

**Questions or need help accessing Chinese clinical trials data?** The technical challenges are significant, but with proper tools and approach, data collection is feasible for research purposes.
