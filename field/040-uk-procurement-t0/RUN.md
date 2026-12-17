# Field Run 040 — UK Find a Tender Prospective Test (T0 Baseline & Pre-Registered Predictions)

FIELD: GOVERNMENT PROCUREMENT (UK Find a Tender Service, OCDS 1.1)
STAGE: PROSPECTIVE FIELD TEST (T0 LOCKED -> T1 SCHEDULED 2027-01-30)
STATUS: OPEN (T0 LOCKED; T1 CHECKPOINT PENDING)
RESULT: T0 baseline (N=28 CPV 85* tenders), lag calibration (n=99 awards), and 3 independent External audits (Grok 4.5, Namazu, GPT-6) locked prior to T1.

## Objective

Test whether a lightweight 4-field state representation (`status`, `cpv`, `tenderPeriod.endDate`, `awardPeriod.startDate`) combined with empirical publication-lag calibration produces falsifiable stage-transition predictions (`T0 -> T1`) on live UK public procurement data without domain-specific fine-tuning, and establish an explicit ground-truth and error taxonomy for post-T1 diagnostic analysis.

## Provenance & T0 Snapshot Parameters

- **T0 Capture Timestamp (UTC):** `2026-12-16T05:42:07Z`
- **Source API:** UK Find a Tender Service OCDS 1.1 API (`https://www.find-tender.service.gov.uk/api/1.0/ocdsReleasePackages`)
- **Tender Scan Window:** 5 pages (`limit=100&stages=tender&updatedTo=2026-12-16T05:42:11`, 500 most recent tender-stage releases).
- **Cohort Selection Filter:** `tender.classification.id` starting with `85` (`CPV 85*` — Health and social work services) AND `tender.tenderPeriod.endDate` within `[2026-12-17, 2027-01-15]`.
- **Observed Cohort Size:** `28` unique `ocid`s (`28` releases; `6` closing `<= 2026-12-31`, `22` closing `2027-01-04 .. 2027-01-15`).
- **API Constraints Verified at T0:**
  - Direct `?ocid=` lookup on `ocdsReleasePackages` returns `HTTP 400 Bad Request`.
  - `/api/1.0/ocdsRecordPackages` returns `HTTP 400 Bad Request`.
  - Incremental polling via `ocdsReleasePackages?updatedFrom=<ISO_UTC>&updatedTo=<ISO_UTC>` is supported and selected for T1.
- **Frozen Raw Artifact:** `t0-snapshot.json` (contains full raw JSON for the 28 cohort tender releases and the 100 calibration award releases).

## Empirical Award Publication Lag Calibration (at T0)

- **Sample:** 100 most recent `stages=award` releases (`updatedTo=2026-12-16T05:42:07`), of which `n = 99` contained both `contracts[0].dateSigned` and `release.date` (`1` release lacked `contracts[0].dateSigned`).
- **Metric:** `release.date - contracts[0].dateSigned` (calendar days).
- **Distribution (`n = 99`):**
  - `min = 0 days`
  - `p25 = 3 days`
  - `median = 15 days`
  - `p75 = 45 days`
  - `p90 = 251 days`
  - `max = 1458 days`
- **Methodological Note (per External Audit):** This calibration measures Contract Details Notice (`CDN`) publication lag conditioned on signed contracts (`contracts[0]`), not total time from `tenderPeriod.endDate` to initial Contract Award Notice (`CAN`), and mixes legal regimes.

## T0 Cohort Register (28 Unique OCIDs, CPV 85*)

| # | ocid | rel_id | pub_date | endDate | awardStart | value_GBP | buyer | title |
|---|---|---|---|---|---|---|---|---|
| 01 | `ocds-h6vhtk-07b804` | `106411-2026` | 2026-11-09 | 2026-12-18 | 2026-12-18 | 465,795.00 | University Hospitals Birmingham NHS Foundation Trust | All Age Community Mild to Moderate Perinatal Mental Health Service |
| 02 | `ocds-h6vhtk-07b3d4` | `105109-2026` | 2026-11-05 | 2026-12-21 | NONE | 25,296,852.00 | Shropshire Council | Shropshire 0-25 Public Health Nursing Service (PHNS) |
| 03 | `ocds-h6vhtk-0790e0` | `101395-2026` | 2026-10-27 | 2026-12-23 | 2026-12-23 | 36,850,000.00 | Tower Hamlets | HAC6052 Integrated Adult Alcohol and Drug Prevention, Treatment and Recovery Service |
| 04 | `ocds-h6vhtk-04cca5` | `093151-2026` | 2026-10-02 | 2026-12-31 | NONE | 2,421,000,000.00 | NHS Highland | HH108-27-HB Adult Social Care Commissioning Flexible Framework |
| 05 | `ocds-h6vhtk-07b8fd` | `106870-2026` | 2026-11-10 | 2026-12-31 | NONE | 30,700,000.00 | Portsmouth Hospitals University NHS Trust | Outpatient Pharmacy Services |
| 06 | `ocds-h6vhtk-07c147` | `110573-2026` | 2026-11-23 | 2026-12-31 | 2026-12-31 | 49,038,410.00 | NHS Lincolnshire Integrated Care Board | Provision of Lincolnshire Primary Care Dental Services and Orthodontics Service |
| 07 | `ocds-h6vhtk-07c559` | `112445-2026` | 2026-11-27 | 2027-01-04 | 2027-01-04 | 607,500.00 | CARIDFF AND VALE UNIVERSITY HEALTH BOARD | Pre Vocational and Vocational Training for People with Mental Health Needs |
| 08 | `ocds-h6vhtk-07bee2` | `109409-2026` | 2026-11-18 | 2027-01-06 | 2027-01-06 | 500,000.00 | Scottish Public Pensions Agency | Provision of a Medical Advisory Service for Scottish Public Pensions Agency |
| 09 | `ocds-h6vhtk-07c518` | `112323-2026` | 2026-11-26 | 2027-01-07 | 2027-02-26 | 50,000.00 | Royal Cornwall Hospital Trust | Echocardiography Insourcing 26 11 |
| 10 | `ocds-h6vhtk-0784d6` | `113408-2026` | 2026-12-01 | 2027-01-08 | 2027-01-08 | 1,095,970.00 | Kent County Council | Deprivation of Liberty Safeguards Mental Health Assessment Service |
| 11 | `ocds-h6vhtk-07c76c` | `113379-2026` | 2026-12-01 | 2027-01-08 | NONE | 332,000.00 | NHS Highland | HH169-27-HB Provision of Advocacy Services for Adults with Drug and Alcohol use problems |
| 12 | `ocds-h6vhtk-0785b3` | `114820-2026` | 2026-12-03 | 2027-01-11 | 2027-01-11 | 390,000.00 | Cambridgeshire County Council | 26100 Smoking Cessation for those with Mental Health Challenges |
| 13 | `ocds-h6vhtk-0785b7` | `114746-2026` | 2026-12-03 | 2027-01-11 | 2027-01-11 | 375,000.00 | Cambridgeshire County Council | 26099 Smoking Cessation for Fenland Homelessness |
| 14 | `ocds-h6vhtk-07c169` | `110637-2026` | 2026-11-23 | 2027-01-11 | 2027-01-11 | 23,195,836.12 | South Lanarkshire Council | Provision of Homelessness Services in South Lanarkshire |
| 15 | `ocds-h6vhtk-07c2a8` | `111244-2026` | 2026-11-24 | 2027-01-12 | NONE | 1,246,475.00 | North Ayrshire Council | Provision of a Mental Health Wellbeing Recovery College and Peer Support Service |
| 16 | `ocds-h6vhtk-07ca02` | `114574-2026` | 2026-12-03 | 2027-01-12 | 2026-12-03 | 6,300,000.00 | NHS Dorset Integrated Care Board | Dorset Community Ophthalmology Service |
| 17 | `ocds-h6vhtk-07d007` | `117375-2026` | 2026-12-11 | 2027-01-12 | 2026-12-11 | 3,652,900.16 | University Hospitals Birmingham NHS Foundation Trust | Primary Care Tender BHH ED |
| 18 | `ocds-h6vhtk-07ca05` | `114578-2026` | 2026-12-03 | 2027-01-13 | 2027-01-13 | NONE | London Borough of Newham | Healthy Lives Dynamic Purchasing Vehicle - Category 1 Round 16 - Onboarding |
| 19 | `ocds-h6vhtk-07ca08` | `114582-2026` | 2026-12-03 | 2027-01-13 | 2027-01-13 | NONE | London Borough of Newham | Healthy Lives Dynamic Purchasing Vehicle - Category 2 Round 16 - Onboarding |
| 20 | `ocds-h6vhtk-07ca0a` | `114584-2026` | 2026-12-03 | 2027-01-13 | 2027-01-13 | NONE | London Borough of Newham | Healthy Lives Dynamic Purchasing Vehicle - Category 3 Round 16 - Onboarding |
| 21 | `ocds-h6vhtk-07ca0b` | `114585-2026` | 2026-12-03 | 2027-01-13 | 2027-01-13 | NONE | London Borough of Newham | Healthy Lives Dynamic Purchasing Vehicle - Category 4 Round 15 - Onboarding |
| 22 | `ocds-h6vhtk-06d8f0` | `113760-2026` | 2026-12-01 | 2027-01-14 | NONE | NONE | The City of Edinburgh Council | Wellbeing Services for Black & Minority Ethnic Women who have Experienced Domestic Abuse |
| 23 | `ocds-h6vhtk-07beed` | `109437-2026` | 2026-11-18 | 2027-01-14 | 2027-01-18 | NONE | COUNTESS OF CHESTER HOSPITAL NHS FOUNDATION TRUST | National Framework Agreement for the provision of Sexual Health Services |
| 24 | `ocds-h6vhtk-07cd37` | `116027-2026` | 2026-12-08 | 2027-01-14 | 2027-01-14 | 900,000.00 | East Renfrewshire Council | Healthier Minds Wellbeing Service |
| 25 | `ocds-h6vhtk-07ce1a` | `116445-2026` | 2026-12-09 | 2027-01-14 | 2027-01-14 | 900,000.00 | East Renfrewshire Council | Healthier Minds Wellbeing Service |
| 26 | `ocds-h6vhtk-07b664` | `116676-2026` | 2026-12-09 | 2027-01-15 | 2027-01-15 | 3,625,000.00 | London Borough of Ealing Council | Stop Smoking Service |
| 27 | `ocds-h6vhtk-07c742` | `113301-2026` | 2026-12-01 | 2027-01-15 | 2027-01-15 | NONE | SOMERSET NHS FOUNDATION TRUST | Mental Health Community Rehabilitation Services |
| 28 | `ocds-h6vhtk-07d35d` | `118868-2026` | 2026-12-15 | 2027-01-15 | 2027-01-18 | 1,801,152.00 | Westminster City Council | Complex Occupational Therapy Framework |

## Pre-Registered Hypotheses for Checkpoint T1 = 2027-01-30

### Part I — Initial Pre-Registered Formulations (Preserved Verbatim)

- **H1 (Publication-lag dominance over nominal `awardPeriod.startDate`):** Although all 28 tenders have `tenderPeriod.endDate <= 2027-01-15` and 19 have `awardPeriod.startDate <= 2027-01-15`, **fewer than 50% (`<= 13` of `28`)** will have a published `award`-stage release in UK FTS by `T1 = 2027-01-30`.
- **H2 (Sub-cohort ordering by elapsed post-deadline time):** The 6 tenders closing `<= 2026-12-31` (`#01..#06`, 30–43 days elapsed by `2027-01-30`) will show a strictly higher rate of published `award` or formal cancellation/amendment releases by `T1` than the 22 tenders closing `2027-01-04..2027-01-15` (`#07..#28`, 15–26 days elapsed).
- **H3 (Twin-notice resolution):** At least one of the two identical East Renfrewshire Council notices (`#24 ocds-h6vhtk-07cd37` or `#25 ocds-h6vhtk-07ce1a`, published 22.5h apart with identical title, GBP 900,000 value, and `2027-01-14` deadline) will undergo an explicit status change (`cancelled` / `unsuccessful` / `withdrawn` or amendment release) by `T1 = 2027-01-30`, rather than both progressing to independent active awards.
- **H4 (Temporal-inversion notices as administrative artifacts):** The two notices with `awardPeriod.startDate < tenderPeriod.endDate` (`#16 ocds-h6vhtk-07ca02` and `#17 ocds-h6vhtk-07d007`) will NOT produce an `award` release with a contract/award date on or before their nominal `awardPeriod.startDate` (`2026-12-03` / `2026-12-11`); any subsequent release will reflect post-`2027-01-12` activity or an amendment.

### Part II — Pre-T1 Audit Refinements (Registered 2026-12-16 Prior to T1, Following External Audits)

- **H1a (Award-decision / formal termination publication):** By `2027-01-30`, `<= 13` of `28` total OCIDs (and `< 50%` within the `N = 23` standard competitive/framework sub-cohort excluding the 4 Newham DPV onboarding notices `#18..#21` and `#04` flexible framework) will publish a confirmed award-intention/award decision (`CAN` / PSR award notice / legacy award notice) or formal termination. Contract Details Notices (`CDN`, `G7`) are tracked separately under **H1b** rather than conflated with initial award decisions.
- **H1b (Contract Details / concluded contract publication):** Report separately the count of OCIDs publishing actual concluded contract details (`contracts[].dateSigned` / `CDN`, `G7`) by `2027-01-30` (expected lower than `H1a` due to standstill and 30/120-day CDN windows).
- **H2-R (Equal-window post-deadline comparison):** Comparing `#01..#06` (`n = 6`) vs `#07..#28` (`n = 22`) over an identical **15-day post-deadline observation window** (`P(first qualifying award decision or formal termination published within 15 days after original tenderPeriod.endDate)`), excluding non-terminal tender amendments and DPV onboarding, `#01..#06` will exceed `#07..#28` by at least **15 percentage points**. Supplement with right-censored survival tracking across all 28 OCIDs.
- **H3-R (Twin-notice linkage & independence audit):** By `2027-01-30`, `#24` (`ocds-h6vhtk-07cd37`) and `#25` (`ocds-h6vhtk-07ce1a`) will resolve into one of four explicit classifications: (1) one cancelled/withdrawn/replaced; (2) explicit cross-reference link in amendments/relatedProcesses; (3) confirmed distinct lot/package structure in `tender.lots` or documents; or (4) independent award events to distinct suppliers/contracts (falsifying duplication).
- **H4-R1 & H4-R2 (Temporal consistency vs field-correction audit):**
  - `H4-R1`: Neither `#16` nor `#17` will record an actual award decision (`awards[].date`) or contract signature (`contracts[].dateSigned`) on or before `2027-01-12`.
  - `H4-R2`: Classify post-T0 field behavior for `#16` and `#17` (`awardPeriod.startDate == pub_date`) into `corrected | unchanged | superseded | unexplained | no new release`.

## Method & External Audit Passes

Four independent passes completed at T0 (`2026-12-16`):
- **Lead / Admin pass (`ADM-MS9..MS21`):** API probe, lag calibration (`n = 99`), T0 cohort extraction (`N = 28`), anomaly identification, and hypothesis formulation.
- **Grok 4.5 (`MS1`, xAI, clean chat):** `external-grok-4.5-ms1.md`
- **Namazu (`MS1`, Sakana AI, clean chat):** `external-namazu-ms1.md`
- **GPT-6 (`MS1`, OpenAI, clean chat):** `external-gpt-6-ms1.md`

See `SYNTHESIS.md` for comparative synthesis, T1 polling protocol, and ground-truth/error taxonomies (`G0–G15`, `E1–E12`).

---
PROMPT RECORD: UNKNOWN — PROMPT NOT PRESERVED.
See meta/REVISION-NOTICES.md RN-001 (2026-12-17).
Original T0 content above is unchanged.
