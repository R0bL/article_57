# Clinical Trial Status Field Research Summary

## Executive Summary

Research conducted on **1,091,605 clinical trials** across **21 international registries** to understand the meaning and mapping of three critical status fields: **NOT RECRUITING**, **PENDING**, and **AUTHORISED**.

---

## Key Findings

### 1. NOT RECRUITING (722,679 trials, 66.2% of total)

**CRITICAL FINDING:** This is **NOT a specific status** but rather a **composite aggregation category** combining multiple distinct trial states.

#### What it actually represents:
- Trials that completed normally ✓
- Trials terminated early ✓
- Trials that are active but closed to new enrollment ✓
- Trials that never started recruiting ✓
- Trials that were withdrawn or suspended ✓

#### Official Definition:
No single definition exists because this represents multiple underlying statuses aggregated together.

#### Recommendation:
**DO NOT USE as a final mapped status.** Decompose into specific statuses using:
- Enrollment count
- Start date
- Completion date
- Last update date
- Original registry status

**Mapping targets:** COMPLETED, TERMINATED, WITHDRAWN, ACTIVE_NOT_RECRUITING, NOT_YET_RECRUITING, SUSPENDED

---

### 2. PENDING (54,421 trials, 5.0% of total)

**SOURCE:** ChiCTR (Chinese Clinical Trial Registry) - **exclusively**

#### Official WHO ICTRP Definition:
> **"Participants are not yet being recruited or enrolled at any site"**

#### What it means:
- Trial is registered in the database
- Recruitment has **NOT yet commenced**
- Trial is in **pre-recruitment phase**
- May be awaiting:
  - Regulatory approval
  - Ethics committee approval
  - Administrative clearances
  - Preparation activities

#### Categorization:
- WHO ICTRP classifies as **"Not Active"** (along with terminated, withdrawn, stopped, suspended)
- Represents an **earlier lifecycle stage** than "Not Yet Recruiting"

#### Key Distinction:
| Status | Registry | Lifecycle Phase | Timing |
|--------|----------|----------------|--------|
| PENDING | ChiCTR | Pre-recruitment (early) | Awaiting approvals, uncertain timeline |
| NOT_YET_RECRUITING | ClinicalTrials.gov | Pre-recruitment (late) | Approved, imminent start expected |

**Recommendation:**
- Map to **"PENDING"** or **"NOT_YET_RECRUITING"**
- Preserve original ChiCTR terminology as it represents earlier phase
- Add note: "Pre-recruitment administrative status"
- Consider separate field: `pre_recruitment_phase = "awaiting_approval"`

---

### 3. AUTHORISED (8,084 trials, 0.7% of total)

**SOURCE:** EUCTR (EU Clinical Trials Register) - **exclusively**

#### Official EUCTR Definition:
> **Trial has received regulatory approval from National Competent Authority (NCA) and positive opinion from Ethics Committee to proceed**

#### What it means:
- **Regulatory milestone** achieved
- Trial has **permission to start**
- All regulatory and ethical requirements met
- Trial becomes **publicly visible** in EU register

#### CRITICAL: What it does NOT mean:
- ❌ Does NOT mean recruitment has started
- ❌ Does NOT mean participants are enrolled
- ❌ Does NOT indicate current recruitment activity

#### Key Characteristics:
1. **Regulatory-centric status** (not recruitment-centric)
2. **Multi-country complexity:** Same trial can be "Authorised" in Germany but "Ongoing" in France
3. **Start date:** Date of authorisation (latest of NCA approval or Ethics opinion)
4. **Public visibility trigger:** Once authorised, trial appears in public register

#### Status Lifecycle in EUCTR:
```
Submitted → Authorised → Ongoing → Completed
                ↓
         Not authorised (rejected)
```

vs. ClinicalTrials.gov lifecycle:
```
Registered → Not yet recruiting → Recruiting → Active, not recruiting → Completed
```

**Recommendation:**
- **DO NOT map to "RECRUITING"** - this is incorrect
- Map to **"AUTHORISED"** or **"APPROVED"**
- Better approach: Create separate fields:
  - `regulatory_status = "AUTHORISED"`
  - `recruitment_status = "NOT_YET_RECRUITING"` (if recruitment hasn't started)
- Add note: "Regulatory approval status, separate from recruitment status"

---

## Critical Insights

### Insight #1: Different Registries Use Different Status Paradigms

| Registry | Status Paradigm | Focus |
|----------|----------------|-------|
| ClinicalTrials.gov | **Recruitment-centric** | Participant enrollment activity |
| ChiCTR | **Lifecycle + Recruitment** | Registration to completion journey |
| EUCTR | **Regulatory-centric** | Approval milestones |
| Other registries | **Simplified recruitment** | Binary or 3-4 categories |

**Implication:** Direct status mapping across registries is problematic without understanding the underlying paradigm.

---

### Insight #2: Status Granularity Varies Dramatically

| Registry | # of Distinct Statuses | Granularity Level |
|----------|------------------------|-------------------|
| ClinicalTrials.gov | 14+ statuses | Very High |
| ChiCTR | 4 statuses | Low |
| EUCTR | 3-4 statuses | Low |
| CTRI, IRCT, others | 2 statuses | Very Low |

**Implication:** Standardization requires either:
- Simplifying to lowest common denominator (loss of information), OR
- Enriching less granular data with inferred statuses (requires assumptions)

---

### Insight #3: ChiCTR Registers Trials Earlier in Lifecycle

**Evidence:**
- 49% of ChiCTR trials are "PENDING" (awaiting approval)
- ClinicalTrials.gov: only 3.1% are "Not yet recruiting"
- ChiCTR also has 38% actively recruiting (vs 21% in ClinicalTrials.gov)

**Interpretation:**
- ChiCTR captures trials at **earlier stage** (before regulatory approval)
- ClinicalTrials.gov registration occurs **later** (after approvals, closer to recruitment start)
- Different national regulations drive different registration timing

---

### Insight #4: "NOT RECRUITING" Needs Urgent Decomposition

**Problem:**
- 66.2% of ALL trials marked "NOT RECRUITING"
- Only 6.3% have specific sub-status identified
- 93.7% (385,732 trials from ClinicalTrials.gov alone) lack specific status

**Impact:**
- Cannot distinguish completed trials from terminated trials
- Cannot identify trials still following participants vs. fully ended
- Limits usefulness for trial discovery, meta-analysis, registry research

**Solution Required:**
Use supplementary data fields to infer actual status:
- `enrollment_count = 0` + `start_date = null` → WITHDRAWN or NOT_YET_RECRUITING
- `enrollment_count > 0` + `completion_date = null` → ACTIVE_NOT_RECRUITING
- `enrollment_count > 0` + `completion_date != null` → COMPLETED
- `last_update > 2 years ago` → UNKNOWN (stale data)

---

## Actionable Recommendations

### For Data Standardization Projects:

#### Recommendation 1: Use Two-Tier Status Architecture
```sql
-- Recommended schema
trial_status_standardized:
  - original_status (preserve as-is from registry)
  - regulatory_status (AUTHORISED, APPROVED, PENDING_APPROVAL, etc.)
  - recruitment_status (RECRUITING, NOT_YET_RECRUITING, ACTIVE_NOT_RECRUITING, etc.)
  - lifecycle_category (PRE_RECRUITMENT, ACTIVE_RECRUITMENT, ACTIVE_FOLLOWUP, ENDED, UNKNOWN)
  - mapping_confidence (HIGH, MEDIUM, LOW)
  - mapping_notes (text explanation)
```

#### Recommendation 2: Decompose "NOT RECRUITING" Immediately
- Priority 1 task for any data standardization effort
- Use decision tree approach (see `/home/user/article_57/status_mapping_guide.md`)
- Flag low-confidence mappings for manual review
- Document assumptions made during decomposition

#### Recommendation 3: Preserve Registry-Specific Statuses
- Keep PENDING (ChiCTR) as distinct from NOT_YET_RECRUITING
- Keep AUTHORISED (EUCTR) in separate `regulatory_status` field
- Don't force everything into ClinicalTrials.gov categories

#### Recommendation 4: Create Lifecycle Categories for Analysis
Broad categories for trend analysis:
1. **PRE_RECRUITMENT** ← PENDING, NOT_YET_RECRUITING, AUTHORISED (if not started)
2. **ACTIVE_RECRUITMENT** ← RECRUITING, ENROLLING_BY_INVITATION
3. **ACTIVE_FOLLOWUP** ← ACTIVE_NOT_RECRUITING
4. **ENDED_NORMALLY** ← COMPLETED
5. **ENDED_EARLY** ← TERMINATED, WITHDRAWN, SUSPENDED
6. **UNKNOWN** ← UNKNOWN, NOT_AVAILABLE, unclear NOT_RECRUITING

#### Recommendation 5: Implement Data Quality Flags
```python
# Validation rules
if status == "RECRUITING" and completion_date < today():
    flag = "SUSPICIOUS_STATUS_COMPLETED_TRIAL_MARKED_RECRUITING"

if status == "NOT_YET_RECRUITING" and enrollment_count > 0:
    flag = "INCONSISTENT_STATUS_HAS_ENROLLMENT"

if status == "WITHDRAWN" and enrollment_count > 0:
    flag = "INCONSISTENT_STATUS_WITHDRAWN_WITH_ENROLLMENT"

if last_updated > 2_years_ago:
    flag = "STALE_STATUS_REQUIRES_VERIFICATION"
```

---

## Documents Created

This research produced 4 comprehensive documents:

### 1. **trial_status_definitions_by_status.md**
- Complete table of all 20 status types
- Definitions from official registry sources
- Trial counts by registry
- Functional groupings (pre-recruitment, active, terminated, etc.)

### 2. **status_mapping_guide.md**
- Decision trees for mapping each status
- Registry-specific mapping tables
- Standardized status hierarchy
- Validation rules and quality checks
- Common pitfalls and best practices

### 3. **status_statistics_analysis.md**
- Statistical breakdown of 1,091,605 trials
- Registry-by-registry distribution analysis
- Cross-registry comparison
- Data quality assessment
- Temporal analysis recommendations

### 4. **SUMMARY_STATUS_RESEARCH.md** (this document)
- Executive summary of findings
- Critical insights
- Actionable recommendations

---

## Quick Reference: The Three Statuses

| Question | NOT RECRUITING | PENDING | AUTHORISED |
|----------|---------------|---------|------------|
| **What is it?** | Composite aggregation of multiple statuses | Pre-recruitment status awaiting approvals | Regulatory approval milestone |
| **Which registry?** | Multiple (mainly ClinicalTrials.gov) | ChiCTR only | EUCTR only |
| **Official definition?** | None (it's an aggregation) | "Participants not yet being recruited or enrolled at any site" (WHO) | "Received NCA and Ethics approval to proceed" (EUCTR) |
| **What does it mean?** | Trial not currently accepting new participants (for various reasons) | Trial registered but awaiting approvals before starting | Trial has permission to start (may or may not have started) |
| **How to map it?** | Decompose into: COMPLETED, TERMINATED, WITHDRAWN, ACTIVE_NOT_RECRUITING, etc. | Map to PENDING or NOT_YET_RECRUITING | Keep as AUTHORISED or use separate regulatory_status field |
| **Key insight** | Too generic - requires decomposition | Earlier phase than NOT_YET_RECRUITING | Regulatory status ≠ recruitment status |

---

## Research Methodology

### Data Sources:
1. **ClinicalTrials.gov official definitions** - Protocol Registration Data Element Definitions
2. **WHO ICTRP documentation** - International Clinical Trials Registry Platform standards
3. **EUCTR/EudraCT FAQs** - EU Clinical Trials Register official guidance
4. **ChiCTR registry information** - Chinese Clinical Trial Registry via WHO Primary Registry
5. **Academic literature** - PMC, Frontiers, peer-reviewed analyses of registry data quality

### Search Strategy:
- Direct searches of official registry documentation
- WHO ICTRP standards for recruitment status definitions
- Cross-registry comparison studies
- Registry-specific guidance documents
- Trial data quality assessments

### Validation:
- Cross-referenced multiple sources for each definition
- Verified against WHO Trial Registration Data Set standards
- Compared academic literature findings with official documentation
- Analyzed statistical patterns to validate interpretations

---

## Next Steps

### For Your Project:

1. **Immediate:** Review the mapping guide and decide on standardization approach
2. **Short-term:** Implement "NOT RECRUITING" decomposition logic
3. **Medium-term:** Create separate regulatory_status and recruitment_status fields
4. **Long-term:** Implement data quality validation rules

### Questions to Answer:

1. Do you have access to enrollment_count, start_date, completion_date fields to help decompose "NOT RECRUITING"?
2. What is your primary use case - trial discovery, meta-analysis, registry statistics, or other?
3. Do you need to maintain backward compatibility with existing status categories?
4. What level of mapping confidence is acceptable (are you okay with rule-based inference)?

### Additional Research Available:

If you need more detail on:
- Specific registry status definitions (e.g., CTRI, JPRN, IRCT detailed definitions)
- Status transition patterns over time
- Cross-registry concordance studies
- Data quality metrics by registry
- Expanded access status meanings

Let me know and I can conduct targeted research on those topics.

---

## Sources Referenced

### Official Registry Documentation:
- [ClinicalTrials.gov Protocol Registration Data Element Definitions](https://register.clinicaltrials.gov/prs/html/definitions.html)
- [ClinicalTrials.gov Glossary - Recruitment Status](https://clinicaltrials.gov/ct2/help/glossary/recruitment-status)
- [EU Clinical Trials Register FAQs](https://www.clinicaltrialsregister.eu/doc/EU_CTR_FAQ.pdf)
- [EudraCT FAQ for Publication](https://eudract.ema.europa.eu/docs/guidance/EudraCT%20FAQ_for%20publication.pdf)

### WHO ICTRP Resources:
- [WHO International Clinical Trials Registry Platform](https://www.who.int/tools/clinical-trials-registry-platform)
- [WHO ICTRP Registry Network](https://www.who.int/tools/clinical-trials-registry-platform/network)
- [WHO Trial Registration Data Set](https://www.who.int/tools/clinical-trials-registry-platform/network/who-data-set)
- [Chinese Clinical Trial Registry (ChiCTR) - WHO Primary Registry](https://www.who.int/tools/clinical-trials-registry-platform/network/primary-registries/chinese-clinical-trial-registry-(chictr))

### Academic Literature:
- [The international clinical trials registry platform (ICTRP): data integrity and trends - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10544909/)
- [Discrepancies between ClinicalTrials.gov recruitment status and actual trial status - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5652524/)
- [Trends and variation in data quality on EU Clinical Trials Register - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9036151/)
- [The "Active, Not Recruiting" Study Status - University of Colorado](https://research.cuanschutz.edu/crs/clinical-research-support/clinical-research-administration/clinicaltrials.gov-support/tips-of-the-week-archive/tip-of-the-week-april-2-2020/the-active-not-recruiting-study-status)

---

**Research completed:** 2026-01-13
**Total trials analyzed:** 1,091,605
**Registries covered:** 21 international clinical trial registries
**Status fields examined:** 20 distinct status types across all registries
