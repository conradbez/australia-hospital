# Reference table: claims → source → screenshot

- Source files are in `refrences/`.
- Screenshots are in `extracted refrences/`. Each one shows the source filename and sheet/page in its caption.
- The **\*** after a claim links to the original online document. PDF links open at the right page, and web-page links jump to the highlighted text. Spreadsheet links download the `.xlsx`.
- Status key: ✅ matches · ⚠️ close but not exact · ❌ source says something different · ❓ no source found

## 1. Health spending per person (constant 2024–25 prices)

| Claim | Source value | Status | Source file (`refrences/`) | Where in file | Screenshot (`extracted refrences/`) |
|---|---|---|---|---|---|
| Total $8,959 pp (2014–15) [\*][hea-xlsx] | $8,959 | ✅ | `AIHW-HWE-110-HEA-2024-25-data-tables.xlsx` | Sheet `Table 3`, cell C4 | `01a_health-spend-per-person_HEA-2024-25-data-tables_Table3.png` |
| Total $10,614 pp (2024–25), +18.5% [\*][hea-about] [\*][hea-xlsx] | $10,614 (+18.5%) | ✅ | same file, and `web_AIHW-HEA-2024-25-about.html` | `Table 3` C14; "Key findings" on the web page | `01a_…Table3.png`, `01d_health-spend-per-person-2024-25_AIHW-HEA-2024-25-about_web.png` |
| Government ~$4,547 pp (2015) [\*][hea-xlsx] | **~$6,094 pp** ($144,068m ÷ 23.64m people) | ❌ | `AIHW-HWE-110-HEA-2024-25-data-tables.xlsx` | `Table 10` D4; population `Table 37` J3 | `01b_health-spend-by-source_HEA-2024-25-data-tables_Table10a.png`, `01c_population_HEA-2024-25-data-tables_Table37a.png` |
| Government ~$7,430 pp (2025) [\*][hea-xlsx] | ~$7,431 pp ($203,530m ÷ 27.39m) | ✅ | same | `Table 10` D14; `Table 37` J13 | same as above |
| Government +63.4% [\*][hea-xlsx] | **+21.9%** | ❌ | same | derived | — |
| Non-government ~$4,412 pp (2015) [\*][hea-xlsx] | **~$2,864 pp** ($67,710m ÷ 23.64m) | ❌ | same | `Table 10` I4; `Table 37` J3 | `01b_…`, `01c_…` |
| Non-government ~$3,184 pp (2025) [\*][hea-xlsx] | ~$3,181 pp ($87,131m ÷ 27.39m) | ✅ | same | `Table 10` I14; `Table 37` J13 | `01b_…`, `01c_…` |
| Non-government fell −27.8% [\*][hea-xlsx] | **rose +11.1%** | ❌ | same | derived | — |

## 2. Workforce per 100,000 people

| Claim | Source value | Status | Source file | Where in file | Screenshot |
|---|---|---|---|---|---|
| Ahpra-registered 2,719 → 3,619 (+33.1%) [\*][ahpra] | 2025: 959,838 registrants ≈ **3,505 per 100k**. No 2015 figure downloaded. | ❌ / ❓ | `web_Ahpra-annual-report-2024-25-registration.html` | "Registration" bullets | `02b_Ahpra-registrants-2025_Ahpra-annual-report-2024-25-registration_web.png` |
| Doctors 364 → 489 (+34.4%) [\*][wf-doc] | AIHW: **3.9 → 4.5 FTE per 1,000** (390 → 450 per 100k), +15%, 2015→2024 | ❌ | `web_AIHW-health-workforce.html` | "A growing and evolving workforce" paragraph | `02a_workforce-FTE-per-1000-2015-2024_AIHW-health-workforce_web.png` |
| Nurses 1,261 → 1,484 (+17.7%) [\*][wf-nurse] | AIHW: **11.4 → 13.7 FTE per 1,000** (1,140 → 1,370 per 100k), +21% | ❌ | same | same | same |
| (AIHW all registered professions) [\*][wf-all] | 20.5 → 25.9 FTE per 1,000, +26% | — | same | same | same |

## 3. Public hospital FTE staff per 100,000

| Claim | Source value | Status | Source file | Where in file | Screenshot |
|---|---|---|---|---|---|
| 1,488 (2015–16) [\*][hr15-p10] | 360,000 FTE ÷ 24.19m (30 June 2016) ≈ 1,488 | ✅ | `AIHW-21035-Hospital-resources-2015-16.pdf` | PDF p.10 (printed p. viii), Summary | `03a_public-hospital-FTE-2015-16_AIHW-21035-Hospital-resources-2015-16_p10-summary.png` |
| 1,760 (2024–25), +18.3% [\*][hr25-xlsx] [\*][hr-web-fte] | 485,530 FTE ÷ ~27.6m ≈ 1,760 | ✅ | `Hospital-resources-2024-25-Tables.xlsx` | Sheet `Table 3.1`, cell F9 | `03b_public-hospital-FTE-2024-25_Hospital-resources-2024-25-Tables_Table3.1.png` |

## 4. Beds per 1,000 people

| Claim | Source value | Status | Source file | Where in file | Screenshot |
|---|---|---|---|---|---|
| Public 2.54 (2015–16) [\*][hr15-p31] | **2.56** | ⚠️ | `AIHW-21035-Hospital-resources-2015-16.pdf` | PDF p.31 (printed p. 21), Table 2.11 | `04c_beds-per-1000-2015-16_AIHW-21035-Hospital-resources-2015-16_p31-Table2.11.png` |
| Public 2.49 (2024–25), −2.0% [\*][hr-web-beds] [\*][hr25-xlsx] | **2.51** (−2.0% from 2.56) | ⚠️ | `Hospital-resources-2024-25-Tables.xlsx` and `web_AIHW-hospital-resources.html` | `Table 4.5` H9; "Hospitals and average available beds" | `04b_public-beds-per-1000-2024-25_Hospital-resources-2024-25-Tables_Table4.5.png`, `04d_beds-latest-public-and-private_AIHW-hospital-resources_web.png` |
| Private 1.38 (2015–16) [\*][hr15-p31] [\*][hr15-p10] | **1.39** (33,074 licensed beds) | ⚠️ | `AIHW-21035-Hospital-resources-2015-16.pdf` | Table 2.11; Summary p.10 | `04c_…Table2.11.png`, `04a_beds-2015-16_AIHW-21035-Hospital-resources-2015-16_p10-summary.png` |
| Private ~1.32 (July 2024) [\*][hr-web-priv] | Not found. AIHW says 2016–17 (34,300 beds) is the latest comprehensive private-bed data. | ❓ | `web_AIHW-hospital-resources.html` | same paragraph | `04d_…web.png` |
| Combined 3.92 (2015–16) [\*][hr15-p31] | **3.95** | ⚠️ | `AIHW-21035-Hospital-resources-2015-16.pdf` | Table 2.11 | `04c_…Table2.11.png` |
| Combined ~3.80+ (2024), >104,200 beds | Can't be checked: depends on the private figure above. No online source found. | ❓ | — | — | — |

## 5. ED time for admitted patients, 90th percentile

| Claim | Source value | Status | Source file | Where in file | Screenshot |
|---|---|---|---|---|---|
| 11 h 41 m (2014–15) [\*][ed15-p62] [\*][myh-ed] | 11 h 41 m | ✅ | `myhosp-emergency-department-data-extract.xlsx` and `AIHW-19527-ED-care-2014-15.pdf` | Sheet `Time in ED`, cell K51; PDF p.62 (printed p. 50) | `05_ED-admitted-90th-percentile_myhosp-ED-extract_TimeInED.png`, `05-06a_ED-admitted-2014-15_AIHW-19527-ED-care-2014-15_p62.png` |
| *(extra)* 10 h 43 m (2015–16) [\*][ed16-p67] [\*][myh-ed] | 10 h 43 m. Using this as the base instead: +9 h 22 m (+87%) to 2025–26 | ✅ | `AIHW-20407-ED-care-2015-16.pdf` and `myhosp-emergency-department-data-extract.xlsx` | PDF p.67 (printed p. 55), "How long did patients stay?"; `Time in ED` K52 | `05c_ED-admitted-90th-2015-16_AIHW-20407-ED-care-2015-16_p67.png`, `05_…TimeInED.png` |
| 20 h 5 m (2025–26), +8 h 24 m (+72%) [\*][ed-web-90] [\*][ed2526-xlsx] [\*][myh-ed] | 20 h 5 m (+71.9%) | ✅ | same xlsx and `web_AIHW-time-spent-in-emergency.html` | `Time in ED` K62; "In 2025–26" bullets | `05_…TimeInED.png`, `05-06b_ED-admitted-2025-26_AIHW-time-spent-in-emergency_web.png` |
| *(cross-check)* 2025–26 official tables [\*][ed2526-xlsx] | 20:05 (2025–26); 18:57 (2024–25) | ✅ | `Emergency-department-care-2025-26.xlsx` | Sheet `Table 6.1`, row 11 (Total), G11 / F11 | `05d_ED-admitted-90th-2021-22-to-2025-26_ED-care-2025-26-tables_Table6.1.png` |

## 6. Admitted ED patients staying >4 hours (= 100% − % departing within 4 h)

| Claim | Source value | Status | Source file | Where in file | Screenshot |
|---|---|---|---|---|---|
| 70% (2011–12) [\*][myh-ed] | 30% within 4 h → 70% | ✅ | `myhosp-emergency-department-data-extract.xlsx` | Sheet `Time in ED - within 4 hrs`, I111 | `06_ED-admitted-within-4hrs_myhosp-ED-extract_Within4hrs.png` |
| 53% (2014–15) [\*][ed15-p62] [\*][myh-ed] | 47% → 53% | ✅ | same, and `AIHW-19527-ED-care-2014-15.pdf` | I114; PDF p.62 | `06_…png`, `05-06a_…p62.png` |
| Low of 51% (2017–18) [\*][myh-ed] | 49% → 51%. **The same 51% also occurs in 2015–16 and 2016–17.** | ⚠️ | same xlsx | I115–I117 | `06_…png` |
| 70% (2024–25), +17 pts [\*][myh-ed] | 30% → 70% | ✅ | same xlsx | I124 | `06_…png` |
| 72% (2025–26) [\*][ed-web-4h] [\*][myh-ed] | 28% → 72% | ✅ | same xlsx and web page | I125; "28% … completed within 4 hours" | `06_…png`, `05-06b_…web.png` |
| *(cross-check)* 2025–26 official tables [\*][ed2526-xlsx] | 28.2% within 4 h (2025–26) → 71.8% >4 h; 30.1% (2024–25) → 69.9% | ✅ | `Emergency-department-care-2025-26.xlsx` | Sheet `Table 6.3`, row 20 (Total), G20 / F20 | `06b_ED-admitted-within-4hrs-2021-22-to-2025-26_ED-care-2025-26-tables_Table6.3.png` |

## 7. ED short-stay units (SSU): separate figure

**No published figure for time spent *inside* an SSU was found**, either nationally or for any state. The national data item exists ([METEOR 559966][meteor-ssu-los]) and so does an indicator for "% of SSU stays ≤24 hours" ([METEOR 545661][meteor-ssu-ind]), but no published results were found for either.

The closest published figure is NSW-only. It measures time **before** the SSU (arrival → leaving the ED for the SSU), not time in it.

| Figure | Value | Source file | Where in file | Screenshot |
|---|---|---|---|---|
| NSW: % of patients admitted to an ED SSU who left the ED within 4 h, Jul–Sep 2026 [\*][bhi-hq66] | 43.2% (target ≥60%); 43.7% in Jul–Sep 2025 | `BHI_HQ66_Jul-Sep2026_Report.pdf` | PDF p.12 (printed p. 10), key findings; target and trend on p.16 | `07a_NSW-SSU-patients-left-ED-within-4h_BHI_HQ66_Jul-Sep2026_p12.png` |

## Other files in `refrences/`

- `Health-expenditure-Australia-2015-16-20592.pdf` [\*][hea15-pdf]: the 2015–16 spending report (Table A3) used for the earlier Medicare answer.
- `Health-expenditure-Australia-2024-25.pdf` [\*][hea25-pdf]: the full 2024–25 report.
- `ahs-ed2015-16_ch5_tables.xls` [\*][ed1516-ch5]: ED care 2015–16, chapter 5 tables. These cover waiting time to be seen, not length of stay, so they aren't used above.
- `AIHW-PHC-22-Use-of-emergency-departments-for-lower-urgency-care-2017-18-to-2023-24.xlsx`: lower-urgency ED use, 2017–18 to 2023–24. Not used above.
- `BHI_HQ66_Jul-Sep2026_Report.pdf`: NSW Healthcare Quarterly (section 7).

<!-- link targets -->
[hea-xlsx]: https://www.aihw.gov.au/getContentAsset/44735a41-5372-414e-9a18-d25f7c13fe4c/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/AIHW-HWE-110-HEA-2024-25-data-tables.xlsx "AIHW Health expenditure Australia 2024–25 data tables (xlsx) – Tables 3, 10a, 37a"
[hea-about]: https://www.aihw.gov.au/reports/health-welfare-expenditure/health-expenditure-australia-2024-25/contents/about#:~:text=%2410%2C614%20per%20person "AIHW Health expenditure Australia 2024–25 – Key findings"
[hea25-pdf]: https://www.aihw.gov.au/getContentAsset/77adf832-b4e8-44cf-a35f-7c7cf6db1692/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/Health-expenditure-Australia-2024-25.pdf?language=en-AU&inline=true "AIHW Health expenditure Australia 2024–25 (PDF)"
[hea15-pdf]: https://www.aihw.gov.au/getContentAsset/3a34cf2c-c715-43a8-be44-0cf53349fd9d/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/20592.pdf?language=en-AU&inline=true "AIHW Health expenditure Australia 2015–16 (PDF)"
[ahpra]: https://www.ahpra.gov.au/Publications/Annual-reports/Annual-report-2025/Registration.aspx#:~:text=959%2C838 "Ahpra Annual report 2024/25 – Registration"
[wf-doc]: https://www.aihw.gov.au/reports/workforce/health-workforce#:~:text=from%203.9%20to%204.5 "AIHW Health workforce – medical practitioners FTE per 1,000"
[wf-nurse]: https://www.aihw.gov.au/reports/workforce/health-workforce#:~:text=from%2011.4%20to%2013.7 "AIHW Health workforce – nurses FTE per 1,000"
[wf-all]: https://www.aihw.gov.au/reports/workforce/health-workforce#:~:text=from%2020.5%20to%2025.9%20FTE "AIHW Health workforce – all registered professions FTE per 1,000"
[hr15-p10]: https://www.aihw.gov.au/getContentAsset/d37a56cb-dc6b-4b28-a52f-8e00f606ce67/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/21035.pdf?language=en-AU&inline=true#page=10 "AIHW Hospital resources 2015–16 (PDF) – Summary, p.10"
[hr15-p31]: https://www.aihw.gov.au/getContentAsset/d37a56cb-dc6b-4b28-a52f-8e00f606ce67/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/21035.pdf?language=en-AU&inline=true#page=31 "AIHW Hospital resources 2015–16 (PDF) – Table 2.11, p.31"
[hr25-xlsx]: https://www.aihw.gov.au/getContentAsset/5a04c9a2-166c-4624-b735-bc9152b54ded/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/Hospital-resources-2024-25-Tables.xlsx "AIHW Hospital resources 2024–25 data tables (xlsx) – Tables 3.1, 4.5"
[hr-web-fte]: https://www.aihw.gov.au/hospitals/topics/hospital-resources#:~:text=486%2C000%20full%2Dtime%20equivalent%20staff "AIHW Hospital resources – FTE staff"
[hr-web-beds]: https://www.aihw.gov.au/hospitals/topics/hospital-resources#:~:text=2.52%20to%202.51 "AIHW Hospital resources – public beds per 1,000"
[hr-web-priv]: https://www.aihw.gov.au/hospitals/topics/hospital-resources#:~:text=34%2C300%20beds "AIHW Hospital resources – private beds"
[ed15-p62]: https://www.aihw.gov.au/getContentAsset/0fd096e0-b481-4f92-bfe8-98d72f9c8719/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/19527_1.pdf?language=en-AU&inline=true#page=62 "AIHW Emergency department care 2014–15 (PDF) – p.62"
[ed16-p67]: https://www.aihw.gov.au/getContentAsset/ed894387-423b-42cd-8949-90355666f24d/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/20407.pdf.aspx?inline=true#page=67 "AIHW Emergency department care 2015–16 (PDF) – p.67"
[bhi-hq66]: https://www.bhi.nsw.gov.au/__data/assets/pdf_file/0003/1083792/BHI_HQ66_Jul-Sep2026_Report.pdf#page=12 "BHI Healthcare Quarterly Jul–Sep 2026 – p.12"
[meteor-ssu-los]: https://meteor.aihw.gov.au/content/559966 "METEOR 559966 – Length of stay in ED short stay unit"
[meteor-ssu-ind]: https://meteor.aihw.gov.au/content/545661 "METEOR 545661 – SSU stays ≤24 hours indicator"
[ed2526-xlsx]: https://www.aihw.gov.au/getcontentasset/8d93fcde-b284-4f30-a5d3-980c29cf6731/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/emergency-department-care-2025-26.xlsx "AIHW Emergency department care 2025–26 data tables (xlsx) – Tables 6.1, 6.3"
[ed1516-ch5]: https://www.aihw.gov.au/getcontentasset/5192e0be-1298-49dc-bf18-49d2ae273c3c/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/ahs-ed2015-16_ch5_tables.xls "AIHW ED care 2015–16 chapter 5 tables (xls)"
[myh-ed]: https://myhospitalsapi.aihw.gov.au/api/v1/measure-downloads/myh-ed "AIHW MyHospitals emergency department data extract (xlsx download)"
[ed-web-90]: https://www.aihw.gov.au/hospitals/topics/emergency-departments/time-spent-in-emergency#:~:text=20%20hours%2C%205%20minutes "AIHW Time spent in emergency departments – 90th percentile admitted"
[ed-web-4h]: https://www.aihw.gov.au/hospitals/topics/emergency-departments/time-spent-in-emergency#:~:text=more%20than%20one%2Dquarter%20%2828%25%29 "AIHW Time spent in emergency departments – admitted within 4 hours"
