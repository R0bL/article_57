# Clinical Trial Status Field Research Documentation

## Overview

This documentation provides comprehensive research on clinical trial status definitions across **21 international trial registries**, covering **1,091,605 trials**.

The research focuses on three critical status fields:
1. **NOT RECRUITING** (722,679 trials)
2. **PENDING** (54,421 trials - ChiCTR)
3. **AUTHORISED** (8,084 trials - EUCTR)

All definitions are sourced from official registry documentation, WHO ICTRP standards, and peer-reviewed literature.

---

## Documents in This Collection

### 📄 Start Here

**1. [SUMMARY_STATUS_RESEARCH.md](SUMMARY_STATUS_RESEARCH.md)** - **READ THIS FIRST**
- Executive summary of findings
- Critical insights and key discoveries
- Actionable recommendations
- 10-minute read

**2. [QUICK_REFERENCE_STATUS_LOOKUP.md](QUICK_REFERENCE_STATUS_LOOKUP.md)** - **USE THIS DAILY**
- One-page lookup table
- Quick decision trees
- Validation rules
- Patient-facing guidance
- 5-minute reference

---

### 📚 Detailed Documentation

**3. [trial_status_definitions_by_status.md](trial_status_definitions_by_status.md)** - **COMPREHENSIVE DEFINITIONS**
- Complete table of all 20 status types
- Official definitions from source registries
- Trial counts by registry
- Functional groupings
- Recommended mappings
- Full source citations

**4. [status_mapping_guide.md](status_mapping_guide.md)** - **IMPLEMENTATION GUIDE**
- Detailed mapping decision trees
- Registry-specific mapping tables
- Standardized status hierarchy
- Data quality flagging system
- Common pitfalls and best practices
- Validation rules
- Database schema recommendations

**5. [status_statistics_analysis.md](status_statistics_analysis.md)** - **DATA ANALYSIS**
- Statistical breakdown of 1,091,605 trials
- Registry-by-registry distribution
- Cross-registry comparisons
- Data quality assessment
- Temporal analysis recommendations
- Decomposition strategies for "NOT RECRUITING"

---

## Quick Navigation

### I want to...

| Goal | Document to Use | Section |
|------|----------------|---------|
| **Understand what PENDING means** | SUMMARY_STATUS_RESEARCH.md | "2. PENDING" |
| **Understand what AUTHORISED means** | SUMMARY_STATUS_RESEARCH.md | "3. AUTHORISED" |
| **Understand what NOT RECRUITING means** | SUMMARY_STATUS_RESEARCH.md | "1. NOT RECRUITING" |
| **Map a status to standardized value** | QUICK_REFERENCE_STATUS_LOOKUP.md | "All Status Fields - Complete Lookup" |
| **Implement mapping logic** | status_mapping_guide.md | "Standardized Status Mapping Schema" |
| **Get official definition for any status** | trial_status_definitions_by_status.md | Main table |
| **Understand registry differences** | status_statistics_analysis.md | "Registry Comparison Analysis" |
| **Validate my data** | status_mapping_guide.md | "Validation Rules" |
| **See statistical patterns** | status_statistics_analysis.md | "Overview Statistics" |
| **Avoid common mistakes** | QUICK_REFERENCE_STATUS_LOOKUP.md | "Most Common Mistake" |

---

## Key Research Findings

### 🔍 Finding #1: "NOT RECRUITING" is a Composite Category
**NOT RECRUITING is NOT a specific status.** It's an aggregation of multiple distinct trial states:
- Completed trials
- Terminated trials
- Active trials closed to new enrollment
- Trials that never started
- Withdrawn trials
- Suspended trials

**Action Required:** Decompose into specific statuses using enrollment count, dates, and registry-specific fields.

---

### 🔍 Finding #2: "PENDING" is ChiCTR-Specific Pre-Recruitment Status
**Official WHO Definition:** "Participants are not yet being recruited or enrolled at any site"

**What makes it unique:**
- Used exclusively by ChiCTR (Chinese Clinical Trial Registry)
- Represents **earlier lifecycle stage** than ClinicalTrials.gov's "Not Yet Recruiting"
- 49% of ChiCTR trials are PENDING (vs 3.1% "Not yet recruiting" in ClinicalTrials.gov)
- Indicates trials awaiting regulatory/ethics approval

**Action Required:** Preserve as distinct status; map to PENDING or NOT_YET_RECRUITING with note about earlier phase.

---

### 🔍 Finding #3: "AUTHORISED" is Regulatory Status, Not Recruitment Status
**Official EUCTR Definition:** "Trial has received regulatory approval from National Competent Authority (NCA) and positive opinion from Ethics Committee"

**What makes it unique:**
- Used exclusively by EUCTR (EU Clinical Trials Register)
- Represents **regulatory milestone**, not recruitment activity
- DOES NOT mean trial is recruiting
- Trial becomes publicly visible once authorised

**Action Required:** Keep in separate `regulatory_status` field, distinct from `recruitment_status`.

---

## Implementation Recommendations

### Recommended Database Schema

```sql
CREATE TABLE trial_status_mapping (
    trial_id VARCHAR PRIMARY KEY,
    registry_source VARCHAR NOT NULL,

    -- Preserve original
    original_status VARCHAR NOT NULL,
    original_status_raw TEXT,

    -- Standardized fields
    recruitment_status VARCHAR,    -- RECRUITING, NOT_YET_RECRUITING, etc.
    regulatory_status VARCHAR,     -- AUTHORISED, APPROVED, etc.
    lifecycle_stage VARCHAR,       -- PRE_RECRUITMENT, ACTIVE, ENDED, etc.

    -- Quality & provenance
    mapping_confidence VARCHAR,    -- HIGH, MEDIUM, LOW
    mapping_method VARCHAR,        -- DIRECT, RULE_BASED, INFERRED
    mapping_notes TEXT,
    data_quality_flags TEXT[],

    -- Metadata
    last_verified_date DATE,
    last_updated_date DATE,

    -- Supporting fields for decomposition
    enrollment_count INTEGER,
    start_date DATE,
    completion_date DATE
);
```

### Mapping Priority Order

**Priority 1: Decompose "NOT RECRUITING"**
- Affects 66% of all trials
- Use enrollment count, dates, last update to infer actual status
- Flag low-confidence mappings

**Priority 2: Preserve Registry-Specific Statuses**
- Keep PENDING (ChiCTR) as distinct
- Keep AUTHORISED (EUCTR) in separate regulatory_status field
- Don't force into generic categories

**Priority 3: Create Lifecycle Categories**
Broad categories for analysis:
- PRE_RECRUITMENT
- ACTIVE_RECRUITMENT
- ACTIVE_FOLLOWUP
- ENDED_NORMALLY
- ENDED_EARLY
- UNKNOWN

**Priority 4: Implement Data Quality Checks**
- Validate status consistency with dates and enrollment
- Flag trials with outdated status (2+ years unverified)
- Check cross-registry concordance for multi-registered trials

---

## Registry Status Paradigms

Different registries use different conceptual models:

| Registry | Paradigm | # Statuses | Focus |
|----------|----------|------------|-------|
| **ClinicalTrials.gov** | Recruitment-centric | 14+ | Participant enrollment activity |
| **ChiCTR** | Lifecycle + Recruitment | 4 | Full trial journey from registration to completion |
| **EUCTR** | Regulatory-centric | 3-4 | Regulatory approval milestones |
| **Other registries** | Simplified recruitment | 2-3 | Basic recruiting vs not recruiting |

**Implication:** Direct 1:1 mapping across registries is often impossible without understanding the underlying paradigm.

---

## Data Quality Metrics

### By Registry

| Registry | Total Trials | Unknown Status % | Data Quality |
|----------|--------------|------------------|--------------|
| ClinicalTrials.gov | 558,906 | 0.5% | Excellent |
| ChiCTR | 111,099 | 0% | Excellent |
| EUCTR | 40,086 | 1.6% | Good |
| JPRN | 71,240 | 4.8% | Moderate |
| TCTR | 6,820 | 11.8% | Poor |
| REPEC | 1,336 | 20.4% | Very Poor |

**Recommendation:** Registries with >5% unknown status should be flagged for data quality review.

---

## Use Cases

### Use Case 1: Trial Discovery Platform
**Need:** Help patients find trials they can join

**Recommended Approach:**
- Filter to `recruitment_status IN ('RECRUITING', 'ENROLLING_BY_INVITATION')`
- Exclude `lifecycle_stage = 'ENDED'`
- Show "coming soon" for `lifecycle_stage = 'PRE_RECRUITMENT'`
- Use QUICK_REFERENCE guide for patient-facing language

### Use Case 2: Meta-Analysis / Systematic Review
**Need:** Identify completed trials for evidence synthesis

**Recommended Approach:**
- Decompose "NOT RECRUITING" to find truly COMPLETED trials
- Filter to `lifecycle_stage = 'ENDED_NORMALLY'` AND `recruitment_status = 'COMPLETED'`
- Exclude TERMINATED, WITHDRAWN (incomplete data)
- Validate completion using results_available flag

### Use Case 3: Registry Statistics / Research
**Need:** Analyze trial landscape and trends

**Recommended Approach:**
- Use lifecycle_stage for broad trend analysis
- Preserve original_status for registry-specific analysis
- Account for registry paradigm differences
- See status_statistics_analysis.md for detailed breakdowns

### Use Case 4: Data Integration / Harmonization
**Need:** Combine data from multiple registries

**Recommended Approach:**
- Implement two-tier architecture (regulatory_status + recruitment_status)
- Use mapping guide decision trees
- Implement data quality flags
- Document mapping confidence for each trial

---

## Common Questions Answered

### Q1: Why is "NOT RECRUITING" so problematic?
**A:** It's a catch-all category aggregating 5-10 different underlying statuses. You can't tell if a trial is completed, terminated, or just closed to new enrollment without additional data.

### Q2: Should I treat PENDING and NOT_YET_RECRUITING as the same?
**A:** No. PENDING (ChiCTR) is earlier in the lifecycle - awaiting approvals. NOT_YET_RECRUITING (ClinicalTrials.gov) implies approvals obtained and imminent start.

### Q3: Can I use AUTHORISED to filter for recruiting trials?
**A:** No. AUTHORISED means regulatory approval granted, NOT that recruitment has started. Check recruitment status separately.

### Q4: Which status should I use as "standard"?
**A:** There is no single standard. ClinicalTrials.gov has the most granular system, but you should preserve registry-specific nuances (PENDING, AUTHORISED) rather than force everything into one schema.

### Q5: How do I handle the 722,679 "NOT RECRUITING" trials?
**A:** Use the decomposition logic in status_mapping_guide.md:
- enrollment = 0 + no start date → NOT_YET_RECRUITING or WITHDRAWN
- enrollment > 0 + completion date → COMPLETED
- enrollment > 0 + no completion date → ACTIVE_NOT_RECRUITING
- unclear → flag for review

### Q6: Why does ChiCTR have so many PENDING trials?
**A:** ChiCTR registers trials earlier in the lifecycle (before regulatory approval), while ClinicalTrials.gov typically registers closer to recruitment start.

### Q7: What's the difference between SUSPENDED and TEMPORARY HALT?
**A:** Same meaning, different registries. ChiCTR uses "Temporary halt," ClinicalTrials.gov uses "Suspended." Both mean temporarily paused with possibility of resuming.

### Q8: Should I trust status if last updated >2 years ago?
**A:** No. ClinicalTrials.gov marks these as "UNKNOWN" status. Implement similar logic for other registries.

---

## Validation Checklist

Before deploying your status mapping:

- [ ] Decomposed "NOT RECRUITING" into specific statuses
- [ ] Preserved registry-specific statuses (PENDING, AUTHORISED)
- [ ] Implemented separate regulatory_status and recruitment_status fields
- [ ] Created lifecycle_stage categories for analysis
- [ ] Added mapping_confidence field
- [ ] Implemented data quality flags
- [ ] Validated status consistency with enrollment and dates
- [ ] Tested cross-registry concordance for multi-registered trials
- [ ] Documented mapping assumptions
- [ ] Created test cases for edge cases

---

## Source Attribution

### Official Registry Documentation
- ClinicalTrials.gov Protocol Registration Data Element Definitions
- WHO International Clinical Trials Registry Platform (ICTRP)
- EU Clinical Trials Register (EUCTR) / EudraCT FAQs
- Chinese Clinical Trial Registry (ChiCTR) - WHO Primary Registry

### Academic Literature
- PMC: The international clinical trials registry platform (ICTRP): data integrity and trends
- PMC: Discrepancies between ClinicalTrials.gov recruitment status and actual trial status
- PMC: Trends and variation in data quality on EU Clinical Trials Register

### Data Analyzed
- 1,091,605 trials across 21 international registries
- 20 distinct status types identified
- Data current as of research date: 2026-01-13

---

## Document Updates

| Document | Version | Last Updated | Status |
|----------|---------|--------------|--------|
| README_STATUS_RESEARCH.md | 1.0 | 2026-01-13 | Complete |
| SUMMARY_STATUS_RESEARCH.md | 1.0 | 2026-01-13 | Complete |
| QUICK_REFERENCE_STATUS_LOOKUP.md | 1.0 | 2026-01-13 | Complete |
| trial_status_definitions_by_status.md | 1.0 | 2026-01-13 | Complete |
| status_mapping_guide.md | 1.0 | 2026-01-13 | Complete |
| status_statistics_analysis.md | 1.0 | 2026-01-13 | Complete |

---

## Getting Help

### For questions about:
- **Specific registry definitions** → See trial_status_definitions_by_status.md
- **How to map a status** → See status_mapping_guide.md or QUICK_REFERENCE
- **Statistical patterns** → See status_statistics_analysis.md
- **Quick lookup** → See QUICK_REFERENCE_STATUS_LOOKUP.md
- **Overall understanding** → See SUMMARY_STATUS_RESEARCH.md

### For additional research:
If you need more detailed information on:
- Specific registry status definitions not covered here
- Status transition patterns over time
- Cross-registry concordance studies
- Registry-specific data quality metrics
- Historical evolution of status definitions

Please specify your needs and additional targeted research can be conducted.

---

## License & Usage

This research documentation is provided for informational purposes. All definitions are sourced from official registry documentation and academic literature as cited.

When using this research:
- ✅ Cite original registry sources when publishing
- ✅ Validate mappings against your specific data
- ✅ Test implementation thoroughly before production use
- ✅ Update periodically as registry standards evolve

---

**Research completed:** 2026-01-13
**Researcher:** Claude (Anthropic)
**Scope:** Clinical trial status field definitions across 21 international registries
**Total trials analyzed:** 1,091,605
