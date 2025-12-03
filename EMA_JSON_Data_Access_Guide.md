# EMA JSON Data Access Guide

## Overview
The European Medicines Agency (EMA) provides structured JSON data downloads for automated access to medicines information and regulatory documents.

---

## Official JSON Data Downloads

### Main Download Page
**URL**: https://www.ema.europa.eu/en/about-us/about-website/download-website-data-json-data-format

### Available JSON Files

The EMA provides several JSON data files, updated twice daily (06:00 and 18:00 CET):

#### 1. All Documents (English)
- **Content**: All documents published on EMA website in English
- **Includes**: Product information, guidelines, regulatory documents, translations
- **Use Case**: Comprehensive data extraction, document tracking

#### 2. Medicine Pages
- **Content**: Medicines submitted through centralized procedure
- **Includes**:
  - Medicines under evaluation
  - Authorized medicines
  - Product details and status
- **Use Case**: Tracking regulatory pipeline and approved products

#### 3. Post-Authorization Procedures
- **Content**: Applications to modify marketing authorizations
- **Includes**:
  - Variations (Type IA, IB, II)
  - Extensions of indication
  - Line extensions
- **Use Case**: Monitoring lifecycle management of approved drugs

#### 4. Medicines for Use Outside EU
- **Content**: Scientific opinions for medicines intended for use outside Europe
- **Includes**: Article 58 procedures
- **Use Case**: Global regulatory intelligence

---

## How to Access JSON Data

### Method 1: Direct Download from EMA Website

**Step 1**: Visit the JSON download page
```bash
# The page contains direct download links for each JSON file
https://www.ema.europa.eu/en/about-us/about-website/download-website-data-json-data-format
```

**Step 2**: Download JSON files manually
- Click on the download links provided on the page
- Files are typically named based on content type and date

**Step 3**: Parse JSON in your application

### Method 2: Programmatic Download (if direct URLs available)

**Python Example**:
```python
import requests
import json
from datetime import datetime

# Note: Replace with actual download URLs from the EMA page
# These URLs need to be obtained by visiting the download page

base_url = "https://www.ema.europa.eu"

def download_ema_json(json_file_url, output_path):
    """
    Download EMA JSON data file

    Args:
        json_file_url: Full URL to the JSON file
        output_path: Local path to save the file
    """
    headers = {
        'User-Agent': 'Mozilla/5.0 (Research Project)'
    }

    try:
        response = requests.get(json_file_url, headers=headers, timeout=30)
        response.raise_for_status()

        # Save to file
        with open(output_path, 'w', encoding='utf-8') as f:
            json.dump(response.json(), f, indent=2, ensure_ascii=False)

        print(f"Successfully downloaded to {output_path}")
        return response.json()

    except requests.exceptions.RequestException as e:
        print(f"Error downloading: {e}")
        return None

# Example usage (replace with actual URL from EMA page)
# data = download_ema_json('https://www.ema.europa.eu/path/to/medicines.json', 'ema_medicines.json')
```

**JavaScript/Node.js Example**:
```javascript
const https = require('https');
const fs = require('fs');

function downloadEMAJson(jsonUrl, outputPath) {
    return new Promise((resolve, reject) => {
        https.get(jsonUrl, {
            headers: {
                'User-Agent': 'Mozilla/5.0 (Research Project)'
            }
        }, (response) => {
            let data = '';

            response.on('data', (chunk) => {
                data += chunk;
            });

            response.on('end', () => {
                try {
                    const jsonData = JSON.parse(data);
                    fs.writeFileSync(outputPath, JSON.stringify(jsonData, null, 2));
                    console.log(`Downloaded to ${outputPath}`);
                    resolve(jsonData);
                } catch (error) {
                    reject(error);
                }
            });
        }).on('error', (error) => {
            reject(error);
        });
    });
}

// Example usage
// downloadEMAJson('https://www.ema.europa.eu/path/to/medicines.json', 'ema_medicines.json');
```

### Method 3: Using curl/wget

```bash
# Download with curl (replace URL with actual link from EMA page)
curl -o ema_medicines.json \
  -H "User-Agent: Mozilla/5.0" \
  "https://www.ema.europa.eu/path/to/medicines-data.json"

# Download with wget
wget -O ema_medicines.json \
  --user-agent="Mozilla/5.0" \
  "https://www.ema.europa.eu/path/to/medicines-data.json"
```

---

## Expected JSON Structure

### Medicines Data Structure (Estimated)

Based on EMA's data model, the JSON likely follows this structure:

```json
{
  "metadata": {
    "generated": "2024-12-03T06:00:00Z",
    "version": "1.0",
    "total_records": 1234
  },
  "medicines": [
    {
      "id": "12345",
      "name": "Example Medicine",
      "active_substance": "Active Ingredient Name",
      "marketing_authorization_holder": "Pharmaceutical Company",
      "authorization_date": "2020-01-15",
      "authorization_status": "Authorized",
      "authorization_type": "Centralized",
      "therapeutic_area": "Oncology",
      "atc_code": "L01XX99",
      "orphan_designation": true,
      "conditional_approval": false,
      "epar_url": "https://www.ema.europa.eu/en/medicines/human/EPAR/example-medicine",
      "product_information": {
        "smpc_url": "https://...",
        "patient_leaflet_url": "https://...",
        "labeling_url": "https://..."
      },
      "procedures": [
        {
          "procedure_number": "EMEA/H/C/12345",
          "procedure_type": "Initial authorization",
          "start_date": "2019-06-01",
          "chmp_opinion_date": "2019-11-15",
          "commission_decision_date": "2020-01-15"
        }
      ]
    }
  ]
}
```

---

## Additional JSON APIs from EMA

### 1. SPOR RMS (Referentials Management System)
**Already documented - WORKING API**

```bash
# Get route of administration codes
curl -X GET "https://spor.ema.europa.eu/rmswi/api/ValueSet/route-of-administration" \
  -H "Accept: application/fhir+json"
```

### 2. ePI (Electronic Product Information) - FHIR Format

**Base URL**: https://epi-dev.ema.europa.eu/fhirig/

**Available Resources**:
- Bundle (complete ePI package)
- MedicinalProductDefinition
- RegulatedAuthorization
- AdministrableProductDefinition
- ManufacturedItemDefinition

**Example Endpoints**:
```bash
# Get bundle (complete product information package)
curl "https://epi-dev.ema.europa.eu/fhirig/Bundle/[bundle-id].json"

# Get regulated authorization
curl "https://epi-dev.ema.europa.eu/fhirig/RegulatedAuthorization/[auth-id].json"
```

**Note**: This is a development/pilot implementation. Production endpoints may differ.

### 3. Data.europa.eu Portal

**Dataset**: EPAR Human Medicines
**URL**: https://data.europa.eu/data/datasets/epar-human-medicines

**Available Formats**:
- JSON
- XML
- CSV
- RDF

---

## Parsing EMA JSON Data

### Python Example: Processing Medicines Data

```python
import json
import pandas as pd
from datetime import datetime

def parse_ema_medicines_json(json_file_path):
    """
    Parse EMA medicines JSON and convert to DataFrame
    """
    with open(json_file_path, 'r', encoding='utf-8') as f:
        data = json.load(f)

    # Extract medicines list (adjust based on actual structure)
    medicines = data.get('medicines', [])

    # Convert to DataFrame
    df = pd.json_normalize(medicines)

    # Parse dates
    date_columns = ['authorization_date', 'chmp_opinion_date']
    for col in date_columns:
        if col in df.columns:
            df[col] = pd.to_datetime(df[col], errors='coerce')

    return df

def filter_recent_authorizations(df, months=12):
    """
    Filter medicines authorized in recent months
    """
    cutoff_date = datetime.now() - pd.DateOffset(months=months)
    recent = df[df['authorization_date'] >= cutoff_date]
    return recent.sort_values('authorization_date', ascending=False)

def analyze_by_therapeutic_area(df):
    """
    Group and count by therapeutic area
    """
    return df['therapeutic_area'].value_counts()

# Usage
# df = parse_ema_medicines_json('ema_medicines.json')
# recent_drugs = filter_recent_authorizations(df, months=12)
# therapeutic_distribution = analyze_by_therapeutic_area(df)
```

### R Example: Processing Medicines Data

```r
library(jsonlite)
library(dplyr)
library(lubridate)

# Read JSON file
parse_ema_medicines <- function(json_file_path) {
  data <- fromJSON(json_file_path, flatten = TRUE)

  # Extract medicines (adjust based on actual structure)
  medicines_df <- as.data.frame(data$medicines)

  # Parse dates
  medicines_df <- medicines_df %>%
    mutate(
      authorization_date = as.Date(authorization_date),
      chmp_opinion_date = as.Date(chmp_opinion_date)
    )

  return(medicines_df)
}

# Filter recent authorizations
filter_recent <- function(df, months = 12) {
  cutoff_date <- today() - months(months)

  df %>%
    filter(authorization_date >= cutoff_date) %>%
    arrange(desc(authorization_date))
}

# Analyze by therapeutic area
analyze_therapeutic_areas <- function(df) {
  df %>%
    count(therapeutic_area, sort = TRUE)
}

# Usage
# df <- parse_ema_medicines('ema_medicines.json')
# recent_drugs <- filter_recent(df, months = 12)
# therapeutic_dist <- analyze_therapeutic_areas(df)
```

---

## Integration with Existing EMA Databases

### Combined Data Analysis Example

```python
import requests
import pandas as pd
import json

class EMADataIntegrator:
    """
    Integrate multiple EMA data sources
    """

    def __init__(self):
        self.medicines_df = None
        self.spor_codes = {}

    def load_medicines_json(self, json_path):
        """Load medicines from JSON download"""
        with open(json_path, 'r') as f:
            data = json.load(f)
        self.medicines_df = pd.json_normalize(data.get('medicines', []))
        return self.medicines_df

    def fetch_spor_routes(self):
        """Fetch routes of administration from SPOR API"""
        url = "https://spor.ema.europa.eu/rmswi/api/ValueSet/route-of-administration"
        response = requests.get(url, headers={"Accept": "application/fhir+json"})

        if response.status_code == 200:
            self.spor_codes['routes'] = response.json()
        return self.spor_codes['routes']

    def enrich_with_spor(self):
        """Enrich medicines data with SPOR terminology"""
        # Implementation depends on data structure
        pass

    def export_combined(self, output_path):
        """Export combined dataset"""
        self.medicines_df.to_csv(output_path, index=False)
        print(f"Exported to {output_path}")

# Usage
# integrator = EMADataIntegrator()
# integrator.load_medicines_json('ema_medicines.json')
# integrator.fetch_spor_routes()
# integrator.export_combined('ema_integrated_data.csv')
```

---

## Automation: Scheduled Downloads

### Python Script with Schedule

```python
import schedule
import time
from datetime import datetime

def scheduled_ema_download():
    """
    Download EMA JSON data on schedule
    EMA updates at 06:00 and 18:00 CET
    """
    timestamp = datetime.now().strftime('%Y%m%d_%H%M%S')
    output_file = f'ema_medicines_{timestamp}.json'

    print(f"Starting scheduled download at {datetime.now()}")

    # Replace with actual download URL
    download_ema_json(
        'https://www.ema.europa.eu/path/to/medicines.json',
        output_file
    )

    print(f"Download completed: {output_file}")

# Schedule downloads after EMA updates
schedule.every().day.at("07:00").do(scheduled_ema_download)  # After 06:00 CET update
schedule.every().day.at("19:00").do(scheduled_ema_download)  # After 18:00 CET update

# Keep the script running
while True:
    schedule.run_pending()
    time.sleep(60)
```

### Bash Script with Cron

```bash
#!/bin/bash
# ema_download.sh

TIMESTAMP=$(date +%Y%m%d_%H%M%S)
OUTPUT_DIR="/path/to/data/ema_downloads"
OUTPUT_FILE="${OUTPUT_DIR}/ema_medicines_${TIMESTAMP}.json"

# Create directory if it doesn't exist
mkdir -p "$OUTPUT_DIR"

# Download JSON (replace with actual URL)
curl -o "$OUTPUT_FILE" \
  -H "User-Agent: Mozilla/5.0" \
  "https://www.ema.europa.eu/path/to/medicines.json"

if [ $? -eq 0 ]; then
    echo "Download successful: $OUTPUT_FILE"

    # Keep only last 30 days of downloads
    find "$OUTPUT_DIR" -name "ema_medicines_*.json" -mtime +30 -delete
else
    echo "Download failed"
    exit 1
fi
```

**Crontab entry** (download at 07:30 and 19:30 CET):
```bash
# Edit crontab
crontab -e

# Add these lines (adjust timezone as needed)
30 7 * * * /path/to/ema_download.sh >> /path/to/logs/ema_download.log 2>&1
30 19 * * * /path/to/ema_download.sh >> /path/to/logs/ema_download.log 2>&1
```

---

## Data Quality and Validation

### JSON Schema Validation

```python
import jsonschema
from jsonschema import validate

# Define expected schema (adjust based on actual structure)
ema_medicines_schema = {
    "type": "object",
    "properties": {
        "metadata": {
            "type": "object",
            "properties": {
                "generated": {"type": "string", "format": "date-time"},
                "version": {"type": "string"},
                "total_records": {"type": "integer"}
            },
            "required": ["generated", "total_records"]
        },
        "medicines": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "id": {"type": "string"},
                    "name": {"type": "string"},
                    "active_substance": {"type": "string"},
                    "authorization_status": {"type": "string"}
                },
                "required": ["id", "name"]
            }
        }
    },
    "required": ["medicines"]
}

def validate_ema_json(json_data):
    """
    Validate JSON structure
    """
    try:
        validate(instance=json_data, schema=ema_medicines_schema)
        print("JSON is valid")
        return True
    except jsonschema.exceptions.ValidationError as e:
        print(f"JSON validation error: {e}")
        return False
```

---

## Limitations and Considerations

### Rate Limiting
- No official rate limits documented for JSON downloads
- Downloads are static files, not API calls
- Recommended: Download maximum twice daily (aligned with EMA update schedule)

### Data Freshness
- Files updated at 06:00 and 18:00 CET
- Allow 30 minutes after update time for file generation
- Check `metadata.generated` timestamp in JSON

### Data Completeness
- JSON files contain EMA-managed data (centralized procedure)
- National authorizations: Check individual NCA databases
- Historical data: May be limited to recent authorizations

### Access Restrictions
- Public data: No authentication required
- Some endpoints may implement bot protection
- Respect robots.txt and terms of service

---

## Troubleshooting

### Common Issues

**Problem**: 403 Forbidden errors
```
Solution:
1. Add proper User-Agent header
2. Implement delays between requests
3. Download during off-peak hours
4. Use browser for initial download
```

**Problem**: JSON parsing errors
```
Solution:
1. Validate JSON with online validators
2. Check file encoding (should be UTF-8)
3. Handle special characters properly
4. Use robust JSON parsers with error handling
```

**Problem**: Missing fields
```
Solution:
1. JSON structure may vary by medicine type
2. Use .get() with defaults in Python
3. Check for null/undefined values
4. Validate against schema
```

---

## Getting Actual Download URLs

Since the direct JSON download URLs are not publicly indexed, you need to:

1. **Visit the EMA JSON download page manually**:
   - Go to: https://www.ema.europa.eu/en/about-us/about-website/download-website-data-json-data-format
   - Find the download links on the page
   - Copy the actual URLs

2. **Inspect Network Traffic**:
   ```javascript
   // In browser console after clicking download
   performance.getEntriesByType('resource')
     .filter(r => r.name.includes('.json'))
     .forEach(r => console.log(r.name));
   ```

3. **Check Page Source**:
   ```bash
   # View page source and search for .json links
   curl "https://www.ema.europa.eu/en/about-us/about-website/download-website-data-json-data-format" \
     | grep -o 'href="[^"]*\.json[^"]*"'
   ```

---

## Alternative: Using Data.europa.eu

If direct EMA downloads are difficult, use the EU Open Data Portal:

```python
import requests

# Search for EMA datasets
portal_url = "https://data.europa.eu/api/hub/search/datasets"
params = {
    "filter": "publisher:http://data.europa.eu/88u/dataset/ema",
    "limit": 100
}

response = requests.get(portal_url, params=params)
datasets = response.json()

# Download EPAR dataset in JSON format
for dataset in datasets.get('result', {}).get('results', []):
    if 'epar' in dataset.get('title', '').lower():
        print(f"Found: {dataset['title']}")
        # Download distribution in JSON format
```

---

## Support and Resources

**EMA Data Support**:
- Email: data@ema.europa.eu
- General inquiries: info@ema.europa.eu

**Documentation**:
- JSON Download Page: https://www.ema.europa.eu/en/about-us/about-website/download-website-data-json-data-format
- SPOR Portal: https://spor.ema.europa.eu/
- Clinical Data: https://clinicaldata.ema.europa.eu/

**Related Guides in This Repository**:
- [EMA Regulatory Framework](./EMA_Regulatory_Framework_Data_Sources.md)
- [Data Access Methods](./README.md)
- [Flowcharts](./EMA_Drug_Approval_Process_Flowchart.md)

---

## Next Steps

1. ✅ Visit the EMA JSON download page to get actual URLs
2. ✅ Test download with curl/wget first
3. ✅ Validate JSON structure
4. ✅ Implement automated download script
5. ✅ Integrate with existing data analysis pipeline

---

**Last Updated**: December 2024

**Note**: This guide is based on publicly available information about EMA's JSON data offerings. Actual JSON structure and URLs should be verified by visiting the official EMA download page.
