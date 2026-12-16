# Field Run 040 — T0 Synthesis & T1 Execution Protocol

STATUS: T0 SYNTHESIS COMPLETE — AWAITING T1 CHECKPOINT (`2027-01-30`)

## 1. Core Findings at T0 (`2026-12-16T05:42:07Z`)

1. **[FACT] Live OCDS 1.1 Access & Empirical Lag Skew:** UK Find a Tender Service (`ocdsReleasePackages`) provides unauthenticated real-time OCDS 1.1 JSON. Across `n = 99` recent `award` releases with populated `contracts[0].dateSigned`, publication lag (`release.date - contracts[0].dateSigned`) spans `min = 0d`, `p25 = 3d`, `median = 15d`, `p75 = 45d`, `p90 = 251d`, `max = 1458d`.
2. **[FACT] Cohort Structure (`N = 28`, CPV 85*):** Scanning the 500 most recent `tender` releases yielded 28 unique `ocid`s closing between `2026-12-17` and `2027-01-15`:
   - `6` close `<= 2026-12-31`; `22` close `2027-01-04 .. 2027-01-15`.
   - `22/28` populate `awardPeriod.startDate`: `17` equal `tenderPeriod.endDate` (`77.3%`), `3` are strictly after `tenderPeriod.endDate` (`#09`, `#23`, `#28`), and `2` are strictly before `tenderPeriod.endDate` (`#16`, `#17`).
3. **[OBSERVATION] Three Structural Anomalies Detected at T0:**
   - **Twin notices (`#24` & `#25`):** East Renfrewshire Council published two separate `ocid`s (`07cd37` and `07ce1a`) 22.5 hours apart (`2026-12-08` vs `2026-12-09`) with identical title (*Healthier Minds Wellbeing Service*), value (`900,000.00 GBP`), and deadline (`2027-01-14`).
   - **Temporal inversions (`#16` & `#17`):** NHS Dorset ICB (`07ca02`) and University Hospitals Birmingham (`07d007`) both set `awardPeriod.startDate` equal to their notice publication date (`2026-12-03` and `2026-12-11`), over a month before `tenderPeriod.endDate` (`2027-01-12`).
   - **Same-day nominal award start (`17/22`):** In 77.3% of notices with populated `awardPeriod.startDate`, the calendar date matches `tenderPeriod.endDate`.

## 2. Independent External Audit Synthesis (`Grok 4.5`, `Namazu`, `GPT-6`)

All three External auditors worked in isolated clean chats (`MS1`) with identical T0 data and converged on five critical methodological corrections before T1:

| Audit Dimension | Consensus Across Grok 4.5, Namazu & GPT-6 | Distinct / Complementary Contributions |
|---|---|---|
| **Legal & Jurisdictional Mixing** | `CPV 85*` mixes English **PA2023**, English **Provider Selection Regime (PSR)**, **Scottish procurement / PCS** (`#04`, `#08`, `#11`, `#14`, `#22`, `#24`, `#25`), and **frameworks / DPVs** (`#04`, `#18..#21`). | **GPT-6:** Flagged **PSR Wales** (`#07` Cardiff & Vale UHB) and **PPN 023 light-touch threshold (£663,540)** affecting 6 below-threshold notices (`#01`, `#07`, `#08`, `#11`, `#12`, `#13`, Section 87 rules). |
| **PA2023 `CAN` vs `CDN` Split** | A single binary "award release" conflates initial award intention/decision with post-signing contract publication. | **GPT-6:** Cited PA2023 Section 53 deadlines: `CAN` precedes contract entry (≥8 working days standstill), whereas `CDN` follows contract entry within 30 days (standard) or **120 days** (light-touch). |
| **Lag Calibration (`n = 99`) Biases** | Right-skewed tail (`p90 = 251d`), survivorship bias (excludes cancelled/unsuccessful tenders), and interval mismatch (`release.date - dateSigned` ≠ `award_pub - tender_deadline`). | **GPT-6:** Identified `contracts[0]` first-contract bias in multi-lot/multi-award tenders (`ocid -> award.id -> contract.awardID`). **Namazu:** Recommended competing-risk cancellation baseline. |
| **Hypothesis Stress-Test (`H1–H4`)** | Preserve original `H1–H4` verbatim; add pre-T1 operational refinements separating DPV onboarding (`#18..#21`) from competitive tenders, controlling exposure time in `H2`, testing linkage in `H3`, and separating prediction from field-mapping explanation in `H4`. | **Namazu:** Proposed 15-day equal post-deadline window + `>= 15 pp` threshold (`H2-R`). **GPT-6:** Proposed `H1a` vs `H1b` split and `H4-R1` / `H4-R2` split. |
| **Anomaly Diagnosis** | `#16` and `#17` match `pub_date`, indicating platform/template default mapping or framework call-off inheritance rather than premature contract award. `#24/#25` require checking `tender.lots`, documents, and amendments. | **GPT-6:** Noted that `17/22` same-day `awardPeriod.startDate == tenderPeriod.endDate` can reflect ISO-8601 timestamp truncation (e.g., `12:00` deadline vs `13:00` award start) or contiguous scheduling rather than error. |

## 3. T1 Polling Protocol (`2027-01-30`)

To eliminate pagination drift, stage-filter blindness, and timestamp boundary errors at `T1 = 2027-01-30`:
1. **Freeze Upper Bound:** Record exact `T1_UTC` before issuing the first request and pass both `updatedFrom=2026-12-16T05:42:07` and `updatedTo=<T1_UTC>` on every page request.
2. **Do Not Filter by `stages=award`:** Fetch all stages (`limit=100`, full cursor traversal via `links.next` until exhausted) so `tenderAmendment`, `cancelled`, `withdrawn`, `award`, and `contract` releases are all captured.
3. **Deduplicate & Preserve Full History:** Deduplicate by `(ocid, release.id)` and retain the ordered chain `OCID -> Release 1 .. Release N` without overwriting T0 records.
4. **Preserve Full ISO-8601 Datetimes & Arrays:** Store full timestamps (`release.date`, `package.publishedDate`, `awards[].date`, `contracts[].dateSigned`) and full arrays (`awards[]`, `contracts[]`, `tender.lots[]`, `tender.amendments[]`, `relatedProcesses[]`).
5. **Stratification Tagging:** Classify each of the 28 OCIDs by `jurisdiction` (`England | Scotland | Wales`), `legal_regime` (`PA2023 | PSR_England | PSR_Wales | Scottish | Legacy_Framework_DPS | Below_Threshold | UNKNOWN`), and `procurement_mechanism` (`Competitive | Framework | Framework_CallOff | DPV_Onboarding | Direct_Award | UNKNOWN`).

## 4. T1 Ground-Truth & Error Taxonomies (Pre-Registered)

### Ground-Truth Event Codes (`G0–G15`)
- `G0`: `NO_OBSERVED_UPDATE` (no new release in FTS between T0 and T1)
- `G1`: `TENDER_ACTIVE` (updated, remains active without award/termination)
- `G2`: `TENDER_AMENDED` (terms/documents amended, deadline unchanged)
- `G3`: `DEADLINE_EXTENDED` (`tenderPeriod.endDate` extended)
- `G4`: `AWARD_INTENTION` (Contract Award Notice / standstill notice published prior to contract entry)
- `G5`: `AWARD_CONFIRMED` (award decision confirmed without signed contract details)
- `G6`: `CONTRACT_SIGNED` (`contracts[].dateSigned` recorded)
- `G7`: `CONTRACT_DETAILS_PUBLISHED` (Contract Details Notice / full contract publication)
- `G8`: `CANCELLED_TERMINATED` (explicit cancellation/termination release)
- `G9`: `UNSUCCESSFUL` (completed without award)
- `G10`: `WITHDRAWN_ABANDONED` (withdrawn prior to completion)
- `G11`: `SUPPLIER_ADMITTED` (supplier admitted/onboarded to DPV/DPS/framework)
- `G12`: `CALL_OFF_AWARDED` (individual call-off awarded under framework/DPV)
- `G13`: `REPLACED_REISSUED` (superseded by a new `ocid`)
- `G14`: `MULTIPLE_AWARDS` (multiple lots/suppliers awarded)
- `G15`: `UNRESOLVED` (insufficient/ambiguous data or polling failure prevents classification)

### Diagnostic Error Taxonomy (`E1–E12`)
- `E1`: `API_FAILURE` (HTTP error / timeout during T1 collection)
- `E2`: `PAGINATION_FAILURE` (incomplete cursor traversal)
- `E3`: `BOUNDARY_ERROR` (`updatedFrom`/`updatedTo` boundary mismatch)
- `E4`: `INDEXING_DELAY` (event occurred prior to T1 but indexed in API after T1)
- `E5`: `OCID_LINKAGE_FAILURE` (republished under a new `ocid` without machine link)
- `E6`: `RELEASE_INTERPRETATION` (misclassified `release.tag` or notice type)
- `E7`: `SCHEMA_MAPPING_ERROR` (source system field mapping artifact, e.g., auto-populated `awardPeriod.startDate`)
- `E8`: `MULTI_AWARD_ERROR` (omission caused by inspecting only `awards[0]` / `contracts[0]`)
- `E9`: `LEGAL_REGIME_CONFOUND` (PA2023 vs PSR / Welsh PSR / Scottish PCS / Section 87 rules)
- `E10`: `MECHANISM_CONFOUND` (framework / DPV onboarding vs standard competitive tender)
- `E11`: `ADMINISTRATIVE_DELAY` (genuine buyer delay in publishing notice)
- `E12`: `GENUINE_NO_TRANSITION` (confirmed absence of stage transition by T1)

## 5. Next Step

- **Archiver (`ARC-MS<N>`):** Write `RUN.md`, `SYNTHESIS.md`, `t0-snapshot.json`, and the three raw External transcripts (`external-grok-4.5-ms1.md`, `external-namazu-ms1.md`, `external-gpt-6-ms1.md`) into `field/040-uk-procurement-t0/`, update `meta/changelog.md` and `meta/handoff-current.md`, commit, and push.
- **Checkpoint T1 (`2027-01-30`):** Re-open Run 040 to execute the T1 poll, score `H1–H4` and `H1a/H1b`, `H2-R`, `H3-R`, `H4-R1/H4-R2`, assign `G0–G15` and `E1–E12` per OCID, and close Run 040.
