# Clinical Trial Status Definitions by Status Field

## Comprehensive Mapping Table: Status → Registries → Definitions

| Status | Status Mapping | Registries Using This Status | Total Trials | Official Definition | Recommended Mapping |
|--------|----------------|------------------------------|--------------|---------------------|---------------------|
| **NOT RECRUITING** | ? | ClinicalTrials.gov (411,802), CTRI (83,889), JPRN (53,086), IRCT (29,712), EUCTR (31,223), NTR (20,911), ANZCTR (20,834), ISRCTN (20,072), DRKS (12,595), TCTR (8,104), CRIS (6,820), ReBec (5,432), CTIS (4,626), ITMCTR (4,226), PACTR (4,281), Other/Unknown (2,430), REPEC (1,336), SLCTR (379), RPCEC (384), LBCTR (65) | 722,679 | Composite status encompassing trials not currently accepting new participants. Includes: trials not yet started, trials closed to enrollment but still active with existing participants, suspended trials, terminated trials, and completed trials. | Map to "NOT_RECRUITING" or break down into specific sub-statuses if source data allows distinction |
| **RECRUITING** | Recruiting | ClinicalTrials.gov (118,317), ChiCTR (42,275), CTRI (10,500), JPRN (15,706), IRCT (15,313), NTR (8,160), ANZCTR (5,782), ISRCTN (4,325), DRKS (6,233), TCTR (2,672), CRIS (3,510), ReBec (2,927), CTIS (2,965), ITMCTR (2,760), PACTR (1,284), Other/Unknown (1,150), REPEC (113), SLCTR (144), RPCEC (74), LBCTR (17) | 244,227 | The study is currently recruiting participants. Participants are being actively recruited and enrolled. | Map to "RECRUITING" - Active enrollment status |
| **PENDING** | ? | ChiCTR (54,421) | 54,421 | **WHO ICTRP Definition:** "Participants are not yet being recruited or enrolled at any site." Pre-recruitment phase where trial may be awaiting regulatory approval, ethics committee approval, administrative clearances, or in preparation phases before enrollment begins. Categorized as "Not Active" in WHO ICTRP analysis. | Map to "PENDING" or "NOT_YET_RECRUITING" - Pre-recruitment administrative status |
| **COMPLETED** | Completed | ClinicalTrials.gov (14,304), ChiCTR (14,382), PACTR (2) | 28,688 | The trial has finished and is no longer recruiting or following participants. All trial activities have concluded. | Map to "COMPLETED" - Trial finished |
| **AUTHORISED** | ? | EUCTR (8,083), PACTR (1) | 8,084 | **EUCTR Definition:** Trial has received regulatory approval from National Competent Authority (NCA) and positive opinion from Ethics Committee to proceed. Represents regulatory milestone indicating trial has met all necessary regulatory and ethical requirements to begin. Once authorisation date is entered in EudraCT by NCA, trial becomes publicly visible. Does not necessarily mean recruitment has started—means trial has permission to start. | Map to "AUTHORISED" or "APPROVED" - Regulatory approval granted, may be pre-recruitment |
| **Unknown Status** | Unknown status | CTRI (272), JPRN (3,448), NTR (1,508), ANZCTR (535), ISRCTN (57), DRKS (4), TCTR (806), CRIS (55), ReBec (7), ITMCTR (7), Other/Unknown (5), REPEC (343), SLCTR (8) | 7,055 | Status information is not available or not provided by the registry. | Map to "UNKNOWN" - Missing or unavailable status information |
| **NOT_YET_RECRUITING** | Not yet recruiting | ClinicalTrials.gov (4,841) | 4,841 | **ClinicalTrials.gov Definition:** The study has not started recruiting participants. Used before trial begins enrolling subjects, such as when registered before obtaining IRB approval or finalizing study logistics. Implies more imminent recruitment plans compared to "Pending." | Map to "NOT_YET_RECRUITING" - Pre-recruitment, planned to start soon |
| **ACTIVE_NOT_RECRUITING** | Active, not recruiting | ClinicalTrials.gov (4,601) | 4,601 | **ClinicalTrials.gov Definition:** The study is ongoing, and participants are receiving an intervention or being examined, but potential participants are NOT currently being recruited or enrolled. Indicates enrolled participants are still being followed or treated, but trial is closed to new enrollment. | Map to "ACTIVE_NOT_RECRUITING" - Closed to enrollment, participants still active |
| **UNKNOWN** | Unknown status | ClinicalTrials.gov (3,031) | 3,031 | **ClinicalTrials.gov Definition:** Identifies a study whose last known status was recruiting, not yet recruiting, or active not recruiting, but that has passed its completion date and the status has not been verified within the past 2 years. | Map to "UNKNOWN_UNVERIFIED" - Status outdated/unverified for 2+ years |
| **TERMINATED** | Terminated | ClinicalTrials.gov (1,831) | 1,831 | **ClinicalTrials.gov Definition:** The study has stopped early and will not start again. Recruitment ended prematurely and trial was discontinued. | Map to "TERMINATED" - Prematurely stopped, will not resume |
| **ENROLLING_BY_INVITATION** | Enrolling by invitation | ClinicalTrials.gov (744) | 744 | **ClinicalTrials.gov Definition:** The study is selecting participants from a population decided on by the researchers in advance. Not open to general enrollment; restricted to pre-identified participant pool. | Map to "ENROLLING_BY_INVITATION" - Restricted enrollment, invitation only |
| **NOT AVAILABLE** | Unknown status | EUCTR (660) | 660 | Status indicating the information is not available in the EUCTR system. May indicate administrative or data entry issues. | Map to "UNKNOWN" or "NOT_AVAILABLE" - Information not available |
| **WITHDRAWN** | Withdrawn | ClinicalTrials.gov (330) | 330 | **ClinicalTrials.gov Definition:** The study stopped early, before enrolling its first participant. Trial was cancelled before any enrollment occurred. | Map to "WITHDRAWN" - Cancelled before any enrollment |
| **TEMPORARY HALT** | Suspended | ChiCTR (250) | 250 | Trial recruitment and activities have been temporarily halted. Expected to resume at a later date. Similar to "Suspended" status. | Map to "SUSPENDED" - Temporarily halted, may resume |
| **SUSPENDED** | Suspended | ClinicalTrials.gov (163) | 163 | **ClinicalTrials.gov Definition:** The study has stopped early but may start again. Temporary pause in trial activities with possibility of resumption. | Map to "SUSPENDED" - Temporarily stopped, may restart |
| **WITHHELD** | Others | ClinicalTrials.gov (78) | 78 | FDA status indicating the trial has been placed on clinical hold or withheld from proceeding. Regulatory hold preventing trial from starting or continuing. | Map to "WITHHELD" or "REGULATORY_HOLD" - Regulatory hold status |
| **AVAILABLE** | Others | ClinicalTrials.gov (58) | 58 | Status related to expanded access/compassionate use programs. Investigational drug/device is available outside of clinical trial for patients not eligible for trial enrollment. | Map to "AVAILABLE_EXPANDED_ACCESS" - Expanded access program |
| **NO_LONGER_AVAILABLE** | Others | ClinicalTrials.gov (16) | 16 | Expanded access/compassionate use program is no longer available. Investigational treatment no longer accessible outside trial. | Map to "NO_LONGER_AVAILABLE" - Expanded access ended |
| **APPROVED_FOR_MARKETING** | Others | ClinicalTrials.gov (15) | 15 | The investigational drug/device has received regulatory approval for marketing. Trial product is now commercially available. | Map to "APPROVED_FOR_MARKETING" - Regulatory approval obtained |
| **TEMPORARILY_NOT_AVAILABLE** | Others | ClinicalTrials.gov (4) | 4 | Expanded access/compassionate use program temporarily not available. Temporary pause in expanded access availability. | Map to "TEMPORARILY_NOT_AVAILABLE" - Expanded access temporarily paused |

---

## Status Categories by Functional Grouping

### Pre-Recruitment Statuses
- **PENDING** (ChiCTR): Awaiting administrative/regulatory clearances, not yet recruiting
- **NOT_YET_RECRUITING** (ClinicalTrials.gov): Planned to start soon, not yet recruiting
- **AUTHORISED** (EUCTR): Regulatory approval granted, may not have started recruiting yet

### Active Recruitment Statuses
- **RECRUITING**: Currently enrolling new participants
- **ENROLLING_BY_INVITATION**: Limited enrollment from pre-identified population

### Active Non-Recruitment Statuses
- **ACTIVE_NOT_RECRUITING**: Ongoing with existing participants, closed to new enrollment

### Paused/Suspended Statuses
- **SUSPENDED**: Temporarily stopped, may resume
- **TEMPORARY HALT**: Temporarily halted (ChiCTR variant)

### Terminated/Ended Statuses
- **TERMINATED**: Stopped early, will not resume
- **WITHDRAWN**: Cancelled before any enrollment
- **COMPLETED**: Finished successfully
- **WITHHELD**: Regulatory hold preventing continuation

### Expanded Access Statuses (Non-standard trial statuses)
- **AVAILABLE**: Expanded access program available
- **NO_LONGER_AVAILABLE**: Expanded access ended
- **TEMPORARILY_NOT_AVAILABLE**: Expanded access paused
- **APPROVED_FOR_MARKETING**: Product commercially available

### Unknown/Missing Statuses
- **UNKNOWN**: Outdated/unverified status (2+ years)
- **Unknown Status**: Status not provided
- **NOT AVAILABLE**: Information not available
- **NOT RECRUITING** (when used as composite): Catch-all for various non-recruiting states

---

## Key Insights for Data Mapping

1. **"NOT RECRUITING"** is likely a **composite mapping category** used to aggregate multiple different non-recruiting statuses across registries. This explains the large numbers (411,802 from ClinicalTrials.gov alone).

2. **"PENDING"** is ChiCTR-specific and represents earlier administrative pre-recruitment phase compared to ClinicalTrials.gov's "NOT_YET_RECRUITING."

3. **"AUTHORISED"** is EUCTR-specific and represents regulatory approval status rather than recruitment status, making it unique among trial registries.

4. **Registry-specific variations:**
   - ClinicalTrials.gov has the most granular status distinctions (14 different statuses)
   - ChiCTR uses simpler categories: Recruiting, Pending, Completed, Temporary Halt
   - EUCTR focuses on regulatory lifecycle: Authorised, Ongoing, Completed, Not Available

5. **Mapping recommendation:** When harmonizing across registries, map to the most specific status available from the source data rather than using broad categories like "NOT RECRUITING."

---

## Sources

- [ClinicalTrials.gov Protocol Registration Data Element Definitions](https://register.clinicaltrials.gov/prs/html/definitions.html)
- [ClinicalTrials.gov Glossary - Recruitment Status](https://clinicaltrials.gov/ct2/help/glossary/recruitment-status)
- [WHO International Clinical Trials Registry Platform (ICTRP)](https://www.who.int/tools/clinical-trials-registry-platform)
- [The international clinical trials registry platform (ICTRP): data integrity and trends - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10544909/)
- [Chinese Clinical Trial Registry (ChiCTR) - WHO Registry](https://www.who.int/tools/clinical-trials-registry-platform/network/primary-registries/chinese-clinical-trial-registry-(chictr))
- [EU Clinical Trials Register FAQs - EMA](https://www.clinicaltrialsregister.eu/doc/EU_CTR_FAQ.pdf)
- [EudraCT FAQ for Publication - EMA](https://eudract.ema.europa.eu/docs/guidance/EudraCT%20FAQ_for%20publication.pdf)
- [Discrepancies between ClinicalTrials.gov recruitment status and actual trial status - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5652524/)
- [The "Active, Not Recruiting" Study Status - University of Colorado](https://research.cuanschutz.edu/crs/clinical-research-support/clinical-research-administration/clinicaltrials.gov-support/tips-of-the-week-archive/tip-of-the-week-april-2-2020/the-active-not-recruiting-study-status)
