# Clinical Trial Status Mapping Guide

## Quick Reference: How to Map Status Fields

### Standardized Status Mapping Schema

This guide provides a recommended standardized mapping for harmonizing trial status data across multiple international registries.

---

## 1. PENDING Status Mapping

### Source Status: "PENDING"
- **Primary Registry:** ChiCTR (Chinese Clinical Trial Registry)
- **Trial Count:** 54,421
- **WHO Definition:** "Participants are not yet being recruited or enrolled at any site"

### Mapping Decision Tree:

```
PENDING (ChiCTR)
    ↓
Is there additional context about approval status?
    ├─ Yes, awaiting ethics/regulatory approval
    │   → Map to: "PENDING_APPROVAL"
    │
    ├─ Yes, approved but not yet started
    │   → Map to: "APPROVED_NOT_STARTED" or "NOT_YET_RECRUITING"
    │
    └─ No additional context
        → Map to: "PENDING" (preserve original)
```

**Recommended Standard Mapping:**
- **Primary:** `NOT_YET_RECRUITING`
- **Secondary:** `PENDING` (if you want to preserve ChiCTR-specific terminology)
- **Lifecycle Stage:** Pre-recruitment
- **Equivalent in other registries:**
  - ClinicalTrials.gov: "Not yet recruiting" (similar but more imminent)
  - EUCTR: May appear as "Authorised" (approved) or not yet visible

---

## 2. NOT RECRUITING Status Mapping

### Source Status: "NOT RECRUITING"
- **Registries:** ClinicalTrials.gov, CTRI, JPRN, IRCT, EUCTR, and 15 others
- **Trial Count:** 722,679
- **Definition:** Composite category for trials not accepting new participants

### Mapping Decision Tree:

```
NOT RECRUITING
    ↓
Check source registry for original status:
    ├─ Trial never started
    │   ├─ Cancelled before enrollment
    │   │   → Map to: "WITHDRAWN"
    │   └─ Registered but not started
    │       → Map to: "NOT_YET_RECRUITING" or "PENDING"
    │
    ├─ Trial is ongoing but closed to enrollment
    │   ├─ Still following participants
    │   │   → Map to: "ACTIVE_NOT_RECRUITING"
    │   ├─ All activities completed
    │   │   → Map to: "COMPLETED"
    │   └─ Stopped but may resume
    │       → Map to: "SUSPENDED"
    │
    ├─ Trial stopped permanently
    │   ├─ Stopped early
    │   │   → Map to: "TERMINATED"
    │   └─ Completed as planned
    │       → Map to: "COMPLETED"
    │
    └─ Cannot determine from source data
        → Map to: "NOT_RECRUITING_UNSPECIFIED"
```

**Recommended Standard Mapping:**

**DO NOT use "NOT_RECRUITING" as a final mapped status.** Instead, decompose into specific statuses:

| If Trial State Is... | Map To |
|---------------------|--------|
| Never enrolled anyone, cancelled | `WITHDRAWN` |
| Never enrolled anyone, not cancelled | `NOT_YET_RECRUITING` or `PENDING` |
| Enrolled participants, still following them, closed to new enrollment | `ACTIVE_NOT_RECRUITING` |
| All activities finished | `COMPLETED` |
| Temporarily stopped | `SUSPENDED` |
| Permanently stopped early | `TERMINATED` |
| Unknown which of above | `NOT_RECRUITING_UNSPECIFIED` |

---

## 3. AUTHORISED Status Mapping

### Source Status: "AUTHORISED"
- **Primary Registry:** EUCTR (EU Clinical Trials Register)
- **Trial Count:** 8,083
- **EUCTR Definition:** Received regulatory approval from NCA and Ethics Committee

### Mapping Decision Tree:

```
AUTHORISED (EUCTR)
    ↓
Has recruitment started?
    ├─ Yes, currently recruiting
    │   → Map to: "RECRUITING"
    │
    ├─ Yes, but recruitment completed
    │   → Map to: "ACTIVE_NOT_RECRUITING" or "COMPLETED"
    │
    ├─ No, not yet started
    │   → Map to: "AUTHORISED_NOT_STARTED" or "NOT_YET_RECRUITING"
    │
    └─ Unknown recruitment status
        → Map to: "AUTHORISED" (preserve regulatory status)
```

**Recommended Standard Mapping:**
- **If recruitment status is available:** Use the recruitment status (RECRUITING, NOT_YET_RECRUITING, etc.)
- **If only regulatory status is available:** Map to `AUTHORISED` or `APPROVED`
- **Lifecycle Stage:** Post-approval (may be pre-recruitment, during recruitment, or post-recruitment)
- **Note:** AUTHORISED indicates **regulatory permission**, not recruitment activity

**Special Consideration for EUCTR:**
EUCTR trials often have different statuses in different countries. Best practice:
- If trial is "Authorised" in ANY country → Trial has regulatory approval
- If trial is "Ongoing" in ANY country → Trial is actively recruiting or following participants
- Use the most advanced status if multiple country statuses exist

---

## Standardized Status Hierarchy

### Recommended Final Status Categories (Standardized)

```
1. RECRUITING
   └─ Trial actively enrolling new participants

2. NOT_YET_RECRUITING
   ├─ PENDING (ChiCTR variant - earlier phase)
   ├─ AUTHORISED (EUCTR variant - regulatory approval obtained)
   └─ Trial approved/planned but enrollment not started

3. ENROLLING_BY_INVITATION
   └─ Limited recruitment from pre-identified population

4. ACTIVE_NOT_RECRUITING
   └─ Ongoing with existing participants, closed to new enrollment

5. SUSPENDED
   ├─ TEMPORARY HALT (ChiCTR variant)
   └─ Temporarily paused, may resume

6. COMPLETED
   └─ All trial activities finished

7. TERMINATED
   └─ Stopped early, will not resume

8. WITHDRAWN
   └─ Cancelled before any enrollment

9. WITHHELD
   └─ Regulatory hold

10. UNKNOWN
    ├─ UNKNOWN (ClinicalTrials.gov - status unverified 2+ years)
    ├─ Unknown Status (general - status not provided)
    └─ NOT AVAILABLE (EUCTR variant)

11. EXPANDED_ACCESS (Special category - not standard trials)
    ├─ AVAILABLE
    ├─ NO_LONGER_AVAILABLE
    ├─ TEMPORARILY_NOT_AVAILABLE
    └─ APPROVED_FOR_MARKETING
```

---

## Registry-Specific Mapping Tables

### ClinicalTrials.gov → Standardized Status

| ClinicalTrials.gov Status | Standardized Status | Notes |
|---------------------------|---------------------|-------|
| Recruiting | `RECRUITING` | Direct mapping |
| Not yet recruiting | `NOT_YET_RECRUITING` | Direct mapping |
| Enrolling by invitation | `ENROLLING_BY_INVITATION` | Direct mapping |
| Active, not recruiting | `ACTIVE_NOT_RECRUITING` | Direct mapping |
| Suspended | `SUSPENDED` | Direct mapping |
| Terminated | `TERMINATED` | Direct mapping |
| Completed | `COMPLETED` | Direct mapping |
| Withdrawn | `WITHDRAWN` | Direct mapping |
| Unknown | `UNKNOWN_UNVERIFIED` | Specific type: unverified 2+ years |
| Withheld | `WITHHELD` | Regulatory hold |
| Available | `EXPANDED_ACCESS_AVAILABLE` | Not standard trial status |
| No longer available | `EXPANDED_ACCESS_ENDED` | Not standard trial status |
| Temporarily not available | `EXPANDED_ACCESS_PAUSED` | Not standard trial status |
| Approved for marketing | `APPROVED_FOR_MARKETING` | Product approved |

### ChiCTR → Standardized Status

| ChiCTR Status | Standardized Status | Notes |
|---------------|---------------------|-------|
| Recruiting | `RECRUITING` | Direct mapping |
| Pending | `PENDING` or `NOT_YET_RECRUITING` | Pre-recruitment phase |
| Completed | `COMPLETED` | Direct mapping |
| Temporary halt | `SUSPENDED` | Temporary pause |

### EUCTR → Standardized Status

| EUCTR Status | Standardized Status | Notes |
|--------------|---------------------|-------|
| Ongoing | `RECRUITING` or `ACTIVE_NOT_RECRUITING` | Check if still enrolling |
| Authorised | `AUTHORISED` or `NOT_YET_RECRUITING` | Regulatory approval |
| Completed | `COMPLETED` | Direct mapping |
| Not authorised | `WITHDRAWN` or `REJECTED` | Not approved to proceed |
| Temporarily halted | `SUSPENDED` | Temporary pause |
| Prematurely ended | `TERMINATED` | Stopped early |

### Other Registries → Standardized Status

| Registry | Original Status | Standardized Status | Notes |
|----------|----------------|---------------------|-------|
| All | "Unknown Status" | `UNKNOWN_NOT_PROVIDED` | Status not provided |
| All | "Recruiting" | `RECRUITING` | Universal across registries |
| All | "Completed" | `COMPLETED` | Universal across registries |
| EUCTR | "Not available" | `UNKNOWN_NOT_AVAILABLE` | Information not available |

---

## Data Quality Flags

When mapping statuses, consider adding quality flags:

### Quality Flag Schema:

```json
{
  "original_status": "NOT RECRUITING",
  "mapped_status": "ACTIVE_NOT_RECRUITING",
  "mapping_confidence": "low|medium|high",
  "mapping_method": "rule_based|manual|inferred",
  "registry_source": "ClinicalTrials.gov",
  "mapping_notes": "Inferred from trial completion date and last update",
  "requires_verification": true/false
}
```

### Confidence Levels:

- **High Confidence:**
  - Direct 1:1 mapping (e.g., "Recruiting" → RECRUITING)
  - Original status is specific and unambiguous

- **Medium Confidence:**
  - Mapping requires interpretation (e.g., "Authorised" → NOT_YET_RECRUITING)
  - Status inferred from additional context

- **Low Confidence:**
  - Generic status requiring decomposition (e.g., "NOT RECRUITING" → ?)
  - Insufficient information to determine precise status
  - Conflicting information across data fields

---

## Common Mapping Pitfalls

### ❌ DON'T DO THIS:
1. **Don't preserve "NOT RECRUITING" as final status** without trying to determine specific state
2. **Don't map EUCTR "Authorised" to "RECRUITING"** - it means approved, not necessarily recruiting
3. **Don't assume "PENDING" and "NOT_YET_RECRUITING" are identical** - PENDING is earlier phase
4. **Don't ignore registry-specific nuances** - each registry has different status definitions
5. **Don't map multi-country EUCTR trials using single-country status** - use most advanced status

### ✅ DO THIS:
1. **Preserve original status** in a separate field for reference
2. **Use additional fields** (start date, completion date, enrollment count) to inform mapping
3. **Document mapping logic** and confidence level
4. **Handle registry-specific statuses** appropriately (AUTHORISED, PENDING, etc.)
5. **Create "UNKNOWN" category** for truly ambiguous cases rather than guessing

---

## Validation Rules

### Post-Mapping Validation Checks:

1. **Lifecycle Logic:**
   - WITHDRAWN trials should have enrollment = 0
   - COMPLETED trials should have completion_date populated
   - RECRUITING trials should not have completion_date in the past
   - NOT_YET_RECRUITING trials should not have enrollment > 0

2. **Registry-Specific Rules:**
   - EUCTR AUTHORISED trials should have authorisation_date
   - ChiCTR PENDING trials should have registration_date
   - ClinicalTrials.gov UNKNOWN trials should be 2+ years past completion date

3. **Status Transition Logic:**
   - Valid transitions: PENDING → NOT_YET_RECRUITING → RECRUITING → ACTIVE_NOT_RECRUITING → COMPLETED
   - Invalid transitions: COMPLETED → RECRUITING (red flag)
   - Suspicious transitions: RECRUITING → WITHDRAWN (verify if legitimate)

---

## Summary Recommendations

### For the three statuses you asked about:

| Status | Preserve Original? | Recommended Mapping | Use Case |
|--------|-------------------|---------------------|----------|
| **NOT RECRUITING** | No - decompose | Break into specific statuses: NOT_YET_RECRUITING, ACTIVE_NOT_RECRUITING, COMPLETED, TERMINATED, SUSPENDED, WITHDRAWN | This is too generic for analysis |
| **PENDING** | Yes - preserve | Map to NOT_YET_RECRUITING with note that it's earlier phase | ChiCTR-specific, useful to preserve |
| **AUTHORISED** | Yes - preserve | Keep as AUTHORISED or add "regulatory_status" field separate from "recruitment_status" | EUCTR-specific regulatory milestone |

### Best Practice Architecture:

```sql
-- Recommended database schema
CREATE TABLE trial_status (
    trial_id VARCHAR,
    registry_source VARCHAR,
    status_original VARCHAR,           -- Original status from registry
    status_standardized VARCHAR,       -- Mapped standardized status
    status_lifecycle_category VARCHAR, -- Broader category (pre-recruitment, active, completed, etc.)
    regulatory_status VARCHAR,         -- Separate field for AUTHORISED, APPROVED, etc.
    recruitment_status VARCHAR,        -- Separate field for RECRUITING, NOT_YET_RECRUITING, etc.
    mapping_confidence VARCHAR,        -- high/medium/low
    mapping_notes TEXT,
    last_verified_date DATE
);
```

This separates **regulatory status** (AUTHORISED) from **recruitment status** (RECRUITING, PENDING, etc.) for clearer analysis.
