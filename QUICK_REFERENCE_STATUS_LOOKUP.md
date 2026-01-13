# Clinical Trial Status Quick Reference Guide

## One-Page Lookup Table

### The Three Critical Statuses You Asked About

| Status | Registry | Count | Definition | Recruitment Active? | Map To |
|--------|----------|-------|------------|-------------------|---------|
| **NOT RECRUITING** | Multiple | 722,679 | **COMPOSITE** - Aggregates trials not accepting new participants | ❌ No | Decompose → COMPLETED, TERMINATED, WITHDRAWN, ACTIVE_NOT_RECRUITING, etc. |
| **PENDING** | ChiCTR | 54,421 | Awaiting regulatory/ethics approval; not yet recruiting | ❌ No | PENDING or NOT_YET_RECRUITING (pre-recruitment) |
| **AUTHORISED** | EUCTR | 8,084 | Regulatory approval granted; may or may not have started | ❓ Unknown | AUTHORISED (regulatory status, not recruitment status) |

---

## All Status Fields - Complete Lookup

| Status | Registry Source | What It Means | Can Patients Join? | Stage | Map To |
|--------|----------------|---------------|-------------------|-------|---------|
| **RECRUITING** | All registries | Actively enrolling new participants | ✅ YES | Active | RECRUITING |
| **NOT_YET_RECRUITING** | ClinicalTrials.gov | Approved, planning to start soon | ❌ Not yet | Pre-recruitment | NOT_YET_RECRUITING |
| **PENDING** | ChiCTR | Awaiting approvals, earlier than "not yet recruiting" | ❌ Not yet | Pre-recruitment | PENDING |
| **AUTHORISED** | EUCTR | Regulatory approval obtained | ❓ Check recruitment status | Regulatory milestone | AUTHORISED |
| **ENROLLING_BY_INVITATION** | ClinicalTrials.gov | Restricted enrollment, invitation only | 🔒 Invitation only | Active | ENROLLING_BY_INVITATION |
| **ACTIVE_NOT_RECRUITING** | ClinicalTrials.gov | Following enrolled participants, closed to new enrollment | ❌ No (closed) | Active followup | ACTIVE_NOT_RECRUITING |
| **COMPLETED** | ClinicalTrials.gov, ChiCTR | All trial activities finished | ❌ No (ended) | Ended | COMPLETED |
| **SUSPENDED** | ClinicalTrials.gov | Temporarily paused, may resume | ❌ No (paused) | Paused | SUSPENDED |
| **TEMPORARY HALT** | ChiCTR | Temporarily paused (ChiCTR variant) | ❌ No (paused) | Paused | SUSPENDED |
| **TERMINATED** | ClinicalTrials.gov | Stopped early, will not resume | ❌ No (ended) | Ended | TERMINATED |
| **WITHDRAWN** | ClinicalTrials.gov | Cancelled before any enrollment | ❌ No (cancelled) | Ended | WITHDRAWN |
| **WITHHELD** | ClinicalTrials.gov | Regulatory hold | ❌ No (hold) | Paused | WITHHELD |
| **UNKNOWN** | ClinicalTrials.gov | Status unverified 2+ years | ❓ Unknown | Unknown | UNKNOWN |
| **Unknown Status** | Multiple | Status not provided | ❓ Unknown | Unknown | UNKNOWN |
| **NOT AVAILABLE** | EUCTR | Information not available | ❓ Unknown | Unknown | UNKNOWN |
| **AVAILABLE** | ClinicalTrials.gov | Expanded access available | 🔓 Special access | Expanded access | AVAILABLE (non-trial) |
| **NO_LONGER_AVAILABLE** | ClinicalTrials.gov | Expanded access ended | ❌ No | Expanded access | NO_LONGER_AVAILABLE |
| **TEMPORARILY_NOT_AVAILABLE** | ClinicalTrials.gov | Expanded access paused | ❌ Temporarily | Expanded access | TEMPORARILY_NOT_AVAILABLE |
| **APPROVED_FOR_MARKETING** | ClinicalTrials.gov | Product commercially available | ❌ No (approved) | Post-trial | APPROVED_FOR_MARKETING |
| **NOT RECRUITING** | Multiple | **COMPOSITE** - Various non-recruiting states | ❌ No | Various | **DECOMPOSE** |

---

## Status by Registry

### ClinicalTrials.gov Statuses (Most Granular)
✅ Recruiting
✅ Not yet recruiting
✅ Enrolling by invitation
✅ Active, not recruiting
⏸️ Suspended
🛑 Terminated
🛑 Completed
🛑 Withdrawn
❓ Unknown
🔒 Withheld
💊 Available (expanded access)
💊 No longer available
💊 Temporarily not available
💊 Approved for marketing

### ChiCTR Statuses (Simplified)
⏳ Pending
✅ Recruiting
⏸️ Temporary halt
🛑 Completed

### EUCTR Statuses (Regulatory-Focused)
📋 Authorised
✅ Ongoing (maps to NOT RECRUITING in your data)
🛑 Completed
❓ Not available

### Other Registries (Binary/Simple)
✅ Recruiting
❌ NOT RECRUITING (catch-all)
❓ Unknown Status

---

## Decision Trees

### When You See "NOT RECRUITING":

```
NOT RECRUITING
    ↓
Check enrollment_count:
    │
    ├─ enrollment = 0
    │   ├─ start_date = null → WITHDRAWN or NOT_YET_RECRUITING
    │   └─ start_date exists → TERMINATED (stopped before enrollment)
    │
    ├─ enrollment > 0
    │   ├─ completion_date exists → COMPLETED
    │   ├─ completion_date null + last_update recent → ACTIVE_NOT_RECRUITING
    │   └─ completion_date null + last_update old → UNKNOWN (stale)
    │
    └─ enrollment unknown → NOT_RECRUITING_UNSPECIFIED
```

### When You See "PENDING":

```
PENDING (ChiCTR)
    ↓
This means trial is registered but not yet recruiting
    ↓
Map to: PENDING or NOT_YET_RECRUITING
    ↓
Note: Earlier lifecycle stage than ClinicalTrials.gov "Not yet recruiting"
```

### When You See "AUTHORISED":

```
AUTHORISED (EUCTR)
    ↓
This is REGULATORY status, not RECRUITMENT status
    ↓
Check if additional recruitment status is available:
    │
    ├─ Has "Ongoing" → RECRUITING or ACTIVE_NOT_RECRUITING
    ├─ Has "Completed" → COMPLETED
    ├─ No recruitment status → Keep as AUTHORISED
    │
    └─ Best practice: Use separate fields
        - regulatory_status = AUTHORISED
        - recruitment_status = (check enrollment/dates)
```

---

## Registry-Specific Quick Maps

### ClinicalTrials.gov → Standard

| Original | Standard | Notes |
|----------|----------|-------|
| Recruiting | `RECRUITING` | Direct map |
| Not yet recruiting | `NOT_YET_RECRUITING` | Direct map |
| Enrolling by invitation | `ENROLLING_BY_INVITATION` | Direct map |
| Active, not recruiting | `ACTIVE_NOT_RECRUITING` | Direct map |
| Suspended | `SUSPENDED` | Direct map |
| Terminated | `TERMINATED` | Direct map |
| Completed | `COMPLETED` | Direct map |
| Withdrawn | `WITHDRAWN` | Direct map |
| Unknown | `UNKNOWN` | 2+ years unverified |

### ChiCTR → Standard

| Original | Standard | Notes |
|----------|----------|-------|
| Recruiting | `RECRUITING` | Direct map |
| Pending | `PENDING` | Preserve ChiCTR-specific |
| Completed | `COMPLETED` | Direct map |
| Temporary halt | `SUSPENDED` | Normalize name |

### EUCTR → Standard

| Original | Standard | Notes |
|----------|----------|-------|
| Ongoing | `RECRUITING` or `ACTIVE_NOT_RECRUITING` | Check if still enrolling |
| Authorised | `AUTHORISED` | Preserve regulatory status |
| Completed | `COMPLETED` | Direct map |
| Not available | `UNKNOWN` | Data quality issue |

---

## Lifecycle Stages (Simplified)

| Stage | Statuses Included | Can Join? |
|-------|-------------------|-----------|
| **PRE-RECRUITMENT** | PENDING, NOT_YET_RECRUITING, AUTHORISED (if not started) | ❌ Not yet |
| **ACTIVE RECRUITMENT** | RECRUITING, ENROLLING_BY_INVITATION | ✅ Yes |
| **ACTIVE FOLLOWUP** | ACTIVE_NOT_RECRUITING | ❌ Closed |
| **PAUSED** | SUSPENDED, TEMPORARY HALT, WITHHELD | ❌ Paused |
| **ENDED** | COMPLETED, TERMINATED, WITHDRAWN | ❌ Ended |
| **UNKNOWN** | UNKNOWN, Unknown Status, NOT AVAILABLE | ❓ Unknown |

---

## Top 5 Most Important Facts

### 1. "NOT RECRUITING" is NOT a real status
It's a composite bucket. Always decompose it using enrollment count, dates, and registry-specific fields.

### 2. "PENDING" is earlier than "NOT_YET_RECRUITING"
- **PENDING** (ChiCTR): Awaiting approvals, uncertain timeline
- **NOT_YET_RECRUITING** (ClinicalTrials.gov): Approved, starting soon

### 3. "AUTHORISED" ≠ "RECRUITING"
AUTHORISED means regulatory approval, NOT that the trial is recruiting. Check actual recruitment status separately.

### 4. Different registries, different paradigms
- ClinicalTrials.gov: Recruitment-focused (14 statuses)
- ChiCTR: Lifecycle-focused (4 statuses)
- EUCTR: Regulatory-focused (3-4 statuses)

### 5. Use separate fields for regulatory vs. recruitment status
Best practice schema:
- `original_status` - preserve as-is
- `regulatory_status` - AUTHORISED, APPROVED, etc.
- `recruitment_status` - RECRUITING, NOT_YET_RECRUITING, etc.
- `lifecycle_stage` - PRE_RECRUITMENT, ACTIVE, ENDED, etc.

---

## Red Flags (Data Quality Issues)

| Situation | Red Flag | Action |
|-----------|----------|--------|
| Status = "RECRUITING" but completion_date in past | ⚠️ Suspicious | Flag for review |
| Status = "NOT_YET_RECRUITING" but enrollment_count > 0 | ⚠️ Inconsistent | Check dates |
| Status = "WITHDRAWN" but enrollment_count > 0 | ⚠️ Inconsistent | Verify status |
| Status unchanged for 2+ years | ⚠️ Stale | Mark as UNKNOWN |
| Status = "COMPLETED" but completion_date empty | ⚠️ Incomplete | Request update |

---

## Validation Rules (Quick Check)

```python
# Basic validation logic
if status == "WITHDRAWN" and enrollment_count > 0:
    error = "Cannot be withdrawn with enrollment"

if status == "NOT_YET_RECRUITING" and start_date < today() - 1_year:
    warning = "Suspiciously long 'not yet recruiting' period"

if status == "RECRUITING" and completion_date < today():
    error = "Cannot be recruiting if completed"

if status in ["COMPLETED", "TERMINATED", "WITHDRAWN"] and last_update > 2_years_ago:
    info = "Consider verifying final status"

if status == "AUTHORISED" and recruitment_status is None:
    warning = "Authorised status needs recruitment status clarification"
```

---

## For Patient Trial Searches

**Patient asks: "Can I join this trial?"**

| Status | Answer |
|--------|--------|
| RECRUITING | ✅ "Yes, this trial is actively recruiting. Contact the study team." |
| ENROLLING_BY_INVITATION | 🔒 "This trial only accepts invited participants. Check if you qualify." |
| NOT_YET_RECRUITING | ⏳ "Not yet, but starting soon. Check back later or sign up for notifications." |
| PENDING | ⏳ "Not yet, still awaiting approvals. Check back in a few months." |
| AUTHORISED | ❓ "Approved to proceed, but unclear if recruiting yet. Contact study team." |
| ACTIVE_NOT_RECRUITING | ❌ "No, enrollment is closed. Trial is still active for current participants." |
| SUSPENDED, TEMPORARY HALT | ⏸️ "No, trial is temporarily paused. Check back later." |
| COMPLETED, TERMINATED, WITHDRAWN | ❌ "No, this trial has ended." |
| UNKNOWN, Unknown Status | ❓ "Unclear. Contact the study team for current status." |

---

## Most Common Mistake

### ❌ WRONG:
Mapping everything to simple categories:
- "NOT RECRUITING" → keep as is
- "PENDING" → map to "NOT_RECRUITING"
- "AUTHORISED" → map to "RECRUITING"

### ✅ RIGHT:
Using nuanced, context-aware mapping:
- "NOT RECRUITING" → decompose into COMPLETED, ACTIVE_NOT_RECRUITING, TERMINATED, etc.
- "PENDING" → preserve as PENDING (ChiCTR-specific pre-recruitment phase)
- "AUTHORISED" → separate regulatory_status field, don't conflate with recruitment

---

## File References

Full documentation available in:
- `trial_status_definitions_by_status.md` - Complete definitions table
- `status_mapping_guide.md` - Detailed mapping instructions
- `status_statistics_analysis.md` - Statistical analysis of 1M+ trials
- `SUMMARY_STATUS_RESEARCH.md` - Executive summary

**Quick start:** Read SUMMARY first, then use this lookup for day-to-day reference.
