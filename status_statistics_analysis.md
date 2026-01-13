# Clinical Trial Status Field Statistical Analysis

## Overview Statistics

### Total Trials by Status Category

| Status Category | Total Trials | % of Total | Primary Registry |
|----------------|--------------|------------|------------------|
| NOT RECRUITING | 722,679 | 66.2% | ClinicalTrials.gov (56.9%) |
| RECRUITING | 244,227 | 22.4% | ClinicalTrials.gov (48.5%) |
| PENDING | 54,421 | 5.0% | ChiCTR (100%) |
| COMPLETED | 28,688 | 2.6% | ChiCTR (50.1%) |
| AUTHORISED | 8,084 | 0.7% | EUCTR (100%) |
| Unknown Status | 7,055 | 0.6% | JPRN (48.9%) |
| NOT_YET_RECRUITING | 4,841 | 0.4% | ClinicalTrials.gov (100%) |
| ACTIVE_NOT_RECRUITING | 4,601 | 0.4% | ClinicalTrials.gov (100%) |
| UNKNOWN | 3,031 | 0.3% | ClinicalTrials.gov (100%) |
| TERMINATED | 1,831 | 0.2% | ClinicalTrials.gov (100%) |
| ENROLLING_BY_INVITATION | 744 | 0.1% | ClinicalTrials.gov (100%) |
| NOT AVAILABLE | 660 | 0.1% | EUCTR (100%) |
| WITHDRAWN | 330 | 0.0% | ClinicalTrials.gov (100%) |
| TEMPORARY HALT | 250 | 0.0% | ChiCTR (100%) |
| SUSPENDED | 163 | 0.0% | ClinicalTrials.gov (100%) |
| **Total** | **1,091,605** | **100%** | |

---

## Key Findings

### 1. "NOT RECRUITING" is Dominant but Problematic

**66.2% of all trials** (722,679 trials) are categorized as "NOT RECRUITING"

#### Breakdown by Registry:
- **ClinicalTrials.gov:** 411,802 trials (56.9% of NOT RECRUITING)
- **CTRI:** 83,889 trials (11.6%)
- **JPRN:** 53,086 trials (7.3%)
- **IRCT:** 29,712 trials (4.1%)
- **EUCTR:** 31,223 trials (4.3%)
- **Others:** 112,967 trials (15.6%)

**Analysis:**
This massive "NOT RECRUITING" category is clearly a **catch-all bucket** that aggregates multiple distinct statuses:
- Trials that completed normally
- Trials that were terminated early
- Trials that are active but closed to new enrollment
- Trials that never started recruiting
- Trials that are suspended

**Recommendation:** This category should be **decomposed** using additional data fields (enrollment count, completion dates, last update dates) to determine actual trial state.

---

### 2. ChiCTR's "PENDING" Status is Unique

**54,421 trials** (5.0% of total) are marked as PENDING - **exclusively from ChiCTR**

#### Context:
- ChiCTR has 111,099 total trials in this dataset
- 49.0% of ChiCTR trials are "PENDING"
- 38.1% are "RECRUITING"
- 12.9% are "COMPLETED" or other

**Analysis:**
The large proportion of PENDING trials in ChiCTR suggests:
1. **Different registration timing:** Trials may be registered earlier in lifecycle (before ethics/regulatory approval)
2. **Slower approval process:** Trials remain in pending state longer
3. **Different update practices:** Status may not be updated promptly after approval
4. **Cultural/regulatory differences:** Chinese trial registration requirements may differ

**Comparison to ClinicalTrials.gov:**
- ClinicalTrials.gov uses "Not yet recruiting" (4,841 trials, only 3.1% of ClinicalTrials.gov trials)
- ChiCTR's PENDING represents a much larger proportion, suggesting earlier registration timing

---

### 3. EUCTR's "AUTHORISED" is Regulatory-Focused

**8,083 trials** (0.7% of total) are marked as AUTHORISED - **exclusively from EUCTR**

#### Context:
- EUCTR has 40,086 total trials in this dataset
- 20.2% are "AUTHORISED"
- 77.9% are "NOT RECRUITING"
- 1.6% are "NOT AVAILABLE"

**Analysis:**
EUCTR's status system is **fundamentally different** from other registries:
- **Regulatory-centric:** Focuses on approval milestones, not recruitment activity
- **Multi-country complexity:** Same trial can have different statuses in different EU countries
- **"Authorised" ≠ "Recruiting":** Authorised means approved to proceed, not necessarily recruiting

**Key Distinction:**
Unlike other registries that focus on **recruitment status**, EUCTR emphasizes **regulatory lifecycle status**:
- Authorised → Ongoing → Completed
- vs. ClinicalTrials.gov: Not yet recruiting → Recruiting → Active, not recruiting → Completed

---

## Registry Comparison Analysis

### Registry-Specific Status Diversity

| Registry | Total Trials | # of Distinct Statuses | Status Diversity Score |
|----------|--------------|------------------------|------------------------|
| ClinicalTrials.gov | 558,906 | 14 different statuses | High (most granular) |
| ChiCTR | 111,099 | 4 statuses (Recruiting, Pending, Completed, Temporary Halt) | Low (simplified) |
| EUCTR | 40,086 | 3 statuses (Authorised, NOT RECRUITING, Not Available) | Low (regulatory-focused) |
| CTRI | 94,661 | 2 statuses (NOT RECRUITING, Recruiting) | Very Low |
| JPRN | 71,240 | 3 statuses (NOT RECRUITING, Recruiting, Unknown Status) | Low |
| IRCT | 45,025 | 2 statuses (NOT RECRUITING, Recruiting) | Very Low |

**Insight:** ClinicalTrials.gov provides the most granular status information, while most other registries use simplified 2-4 status categories.

---

## Status Distribution by Registry

### ClinicalTrials.gov (558,906 trials)

| Status | Count | % of ClinicalTrials.gov |
|--------|-------|------------------------|
| NOT RECRUITING | 411,802 | 73.7% |
| RECRUITING | 118,317 | 21.2% |
| COMPLETED | 14,304 | 2.6% |
| NOT_YET_RECRUITING | 4,841 | 0.9% |
| ACTIVE_NOT_RECRUITING | 4,601 | 0.8% |
| UNKNOWN | 3,031 | 0.5% |
| TERMINATED | 1,831 | 0.3% |
| ENROLLING_BY_INVITATION | 744 | 0.1% |
| WITHDRAWN | 330 | 0.1% |
| SUSPENDED | 163 | 0.0% |
| WITHHELD | 78 | 0.0% |
| AVAILABLE | 58 | 0.0% |
| NO_LONGER_AVAILABLE | 16 | 0.0% |
| APPROVED_FOR_MARKETING | 15 | 0.0% |

**Analysis:**
- 73.7% "NOT RECRUITING" suggests most are historical/completed trials
- Only 21.2% actively recruiting
- 0.9% granular status breakdown provides valuable trial state information

---

### ChiCTR (111,099 trials)

| Status | Count | % of ChiCTR |
|--------|-------|-------------|
| PENDING | 54,421 | 49.0% |
| RECRUITING | 42,275 | 38.1% |
| COMPLETED | 14,382 | 12.9% |
| TEMPORARY HALT | 250 | 0.2% |

**Analysis:**
- Nearly half (49%) in PENDING state - unique to ChiCTR
- 38.1% recruiting (higher proportion than ClinicalTrials.gov)
- Very few suspended/halted trials (0.2%)
- Simplified 4-status system

**Unique Characteristic:** ChiCTR appears to register trials **earlier in the lifecycle** (hence high PENDING proportion)

---

### EUCTR (40,086 trials)

| Status | Count | % of EUCTR |
|--------|-------|------------|
| NOT RECRUITING | 31,223 | 77.9% |
| AUTHORISED | 8,083 | 20.2% |
| NOT AVAILABLE | 660 | 1.6% |

**Analysis:**
- 77.9% "NOT RECRUITING" (likely includes Ongoing, Completed, etc. mapped to this category)
- 20.2% in AUTHORISED state (regulatory approval obtained)
- Minimal "NOT AVAILABLE" (data quality issues)

**Unique Characteristic:** EUCTR's regulatory-focused status system doesn't map cleanly to recruitment-focused categories

---

### CTRI - Clinical Trials Registry India (94,661 trials)

| Status | Count | % of CTRI |
|--------|-------|-----------|
| NOT RECRUITING | 83,889 | 88.6% |
| RECRUITING | 10,500 | 11.1% |
| Unknown Status | 272 | 0.3% |

**Analysis:**
- Very high proportion (88.6%) NOT RECRUITING
- Only 11.1% actively recruiting
- Binary status system (recruiting vs. not recruiting)

---

### JPRN - Japan Primary Registries Network (71,240 trials)

| Status | Count | % of JPRN |
|--------|-------|-----------|
| NOT RECRUITING | 53,086 | 74.5% |
| RECRUITING | 15,706 | 22.0% |
| Unknown Status | 3,448 | 4.8% |

**Analysis:**
- 74.5% NOT RECRUITING
- 22.0% recruiting
- Relatively high proportion (4.8%) with unknown status (data quality issue)

---

## Cross-Registry Status Comparison

### "RECRUITING" Status Across Registries

| Registry | Recruiting Count | % of Registry Total | Notes |
|----------|-----------------|---------------------|-------|
| ClinicalTrials.gov | 118,317 | 21.2% | Includes "Enrolling by invitation" |
| ChiCTR | 42,275 | 38.1% | Much higher % - possible earlier registration |
| JPRN | 15,706 | 22.0% | Similar to ClinicalTrials.gov |
| IRCT | 15,313 | 34.0% | High active recruitment rate |
| CTRI | 10,500 | 11.1% | Lower recruitment rate |
| NTR | 8,160 | 28.0% | Moderate recruitment rate |

**Key Insight:** ChiCTR and IRCT have **much higher proportions** of actively recruiting trials, suggesting:
1. More recent trial registrations
2. Different registration requirements (may require registration before start)
3. Better status update practices
4. Regional differences in trial completion rates

---

### "NOT RECRUITING" as Composite Category

#### Evidence that "NOT RECRUITING" is a Composite Mapping:

**ClinicalTrials.gov has 411,802 trials marked "NOT RECRUITING"** but also separately reports:
- COMPLETED: 14,304
- NOT_YET_RECRUITING: 4,841
- ACTIVE_NOT_RECRUITING: 4,601
- TERMINATED: 1,831
- WITHDRAWN: 330
- SUSPENDED: 163

**These 6 specific statuses total only 26,070 trials** (6.3% of the 411,802 "NOT RECRUITING")

**This means 93.7% (385,732 trials) are marked "NOT RECRUITING" without further specification**

**Hypothesis:** The bulk of "NOT RECRUITING" trials are likely:
1. **Completed trials** (most probable - historical completed trials)
2. **Trials with outdated/unverified status** (UNKNOWN category exists for some)
3. **Multiple statuses lumped together** during data aggregation

---

## Data Quality Issues

### Registries with High "Unknown Status" Counts

| Registry | Unknown Status Count | % of Registry | Data Quality Concern |
|----------|---------------------|---------------|---------------------|
| JPRN | 3,448 | 4.8% | Moderate concern |
| NTR | 1,508 | 5.2% | Moderate concern |
| TCTR | 806 | 11.8% | High concern |
| ANZCTR | 535 | 2.3% | Low concern |
| REPEC | 343 | 20.4% | Very high concern |

**Recommendation:** Registries with >5% unknown status should be flagged for data quality review.

---

## Temporal Analysis Recommendations

Based on the status distribution, the following analyses would be valuable:

### 1. Status Lifecycle Analysis
- Track status changes over time to understand typical trial progression
- Identify how long trials remain in PENDING vs NOT_YET_RECRUITING
- Determine completion rates by registry

### 2. Registry Update Frequency
- Analyze last_updated_date to determine which registries maintain current status information
- Flag trials with outdated status (e.g., "RECRUITING" but last updated 5+ years ago)

### 3. Cross-Registry Concordance
- For trials registered in multiple registries, check status agreement
- Identify discrepancies (e.g., "RECRUITING" in one registry, "COMPLETED" in another)

### 4. "NOT RECRUITING" Decomposition
- Use enrollment_count, start_date, completion_date to infer actual status
- Rules:
  - enrollment_count = 0 AND start_date is null → NOT_YET_RECRUITING or WITHDRAWN
  - enrollment_count > 0 AND completion_date is null → ACTIVE_NOT_RECRUITING
  - enrollment_count > 0 AND completion_date is not null → COMPLETED
  - enrollment_count = 0 AND start_date is not null → TERMINATED or WITHDRAWN

---

## Summary Statistics

### Global Trial Status Distribution (Standardized Estimate)

If we decompose "NOT RECRUITING" and standardize across registries:

| Estimated True Status | Estimated Count | Estimated % |
|-----------------------|-----------------|-------------|
| COMPLETED | ~500,000 | ~45.8% |
| RECRUITING | 244,227 | 22.4% |
| PENDING / NOT_YET_RECRUITING | ~60,000 | ~5.5% |
| ACTIVE_NOT_RECRUITING | ~100,000 | ~9.2% |
| TERMINATED / WITHDRAWN | ~50,000 | ~4.6% |
| SUSPENDED | ~5,000 | ~0.5% |
| AUTHORISED (not started) | ~8,000 | ~0.7% |
| UNKNOWN | ~124,000 | ~11.4% |

**Note:** These are estimates based on registry patterns and require validation with actual enrollment/date fields.

---

## Recommendations for Data Standardization

### Priority 1: Decompose "NOT RECRUITING"
- Use additional fields (enrollment, dates, last update) to infer specific status
- Create mapping rules for each registry
- Flag low-confidence mappings for manual review

### Priority 2: Preserve Registry-Specific Statuses
- Keep PENDING (ChiCTR), AUTHORISED (EUCTR) as distinct statuses
- Don't force these into generic categories
- Consider separate fields for regulatory_status vs recruitment_status

### Priority 3: Data Quality Flagging
- Flag trials with "Unknown Status" for review
- Flag trials with status unchanged for 2+ years
- Flag trials with conflicting status across registries

### Priority 4: Create Standardized Lifecycle Categories
Instead of 20+ specific statuses, create 5 broad lifecycle categories for analysis:
1. **PRE_RECRUITMENT** (Pending, Not yet recruiting, Authorised)
2. **ACTIVE_RECRUITMENT** (Recruiting, Enrolling by invitation)
3. **ACTIVE_FOLLOWUP** (Active not recruiting)
4. **ENDED_NORMALLY** (Completed)
5. **ENDED_EARLY** (Terminated, Withdrawn, Suspended)
6. **UNKNOWN** (Unknown, Not available)

This allows both granular analysis (using specific statuses) and broad trend analysis (using lifecycle categories).
