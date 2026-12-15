# Country Comparison Table

Checked on 2026-12-15. Every figure below comes from a downloaded source file (`refrences/`, `refrences/intl/`) or from a page cited in the sources table, unless it's marked ❓.

**How to read it**
- Rows 1–5 use **OECD Health Statistics** for all 4 countries, so the countries are measured the same way. Australia's own AIHW figures, which use different definitions, are in *italics*.
- `e` = OECD estimate, `p` = OECD provisional.
- "2025" means the latest year available, shown in each cell.

| Audit Dimension | Australia | United Kingdom | United States | Switzerland |
| --- | --- | --- | --- | --- |
| **Health spend per person**<br>*(USD PPP, 2025 prices)* | 2015: $6,423<br>2025: $8,171 e<br>(+27.2%)<br>*AIHW, real A$: 8,959 → 10,614 (+18.5%)* | 2015: $5,972<br>2025: $7,328 p<br>(+22.7%) | 2015: $12,261<br>2025: $15,843 e<br>(+29.2%) | 2015: $9,115<br>2025: $10,634 p<br>(+16.7%) |
| **Government / compulsory share of spending**<br>*(OECD HF1)* | 2015: 68.8%<br>2025: 73.1% e<br>(+4.3 pp)<br>*AIHW: 68.0% → 70.0%* | 2015: 78.7%<br>2025: 81.3% p<br>(+2.6 pp) | 2015: 82.8%<br>2025: 83.2% e<br>(+0.4 pp)<br>Government only (HF11): 27.0% → 27.4%. HF1 counts ACA-era compulsory private insurance as "compulsory". | 2015: 67.6%<br>2025: 69.2% p<br>(+1.6 pp)<br>(includes mandatory basic insurance, KVG/LAMal) |
| **Doctors per 100k**<br>*(practising)* | 2015: 351<br>2024: 429<br>(+22.2%)<br>*AIHW FTE: ~390 → ~450* | 2015: 277<br>2024: 349<br>(+26.0%) | 2015: 257<br>2022: 271<br>(+5.4%) | 2015: 420<br>2024: 466<br>(+11.0%) |
| **Nurses per 100k**<br>*(practising; US = professionally active)* | 2015: 1,139<br>2024: 1,342<br>(+17.8%)<br>*AIHW FTE: ~1,140 → ~1,370* | 2015: 791<br>2024: 929<br>(+17.4%) | 2015: 1,127<br>2024: 1,259<br>(+11.7%) | 2015: 1,658<br>2024: 1,902<br>(+14.7%) |
| **Hospital beds per 1,000** | 2015: 3.82<br>2025: ❓ (OECD series stops at 2016: 3.84)<br>*AIHW: 3.95 combined (2015–16); public only 2.56 → 2.51* | 2015: 2.61<br>2024: 2.44<br>(−6.5%) | 2015: 2.79<br>2022: 2.74<br>(−1.8%) | 2015: 4.73<br>2024: 4.20<br>(−11.2%) |
| **Median ED wait**<br>*(arrival to seeing a clinician)* | 2014–15: 18 min<br>2025–26: 18 min<br>(0%) | 2015: ~54 min (monthly range 46–58)<br>2025: ❓ (series discontinued; no replacement found) | 2015: 18 min<br>2022: 16 min<br>(−11%) | ❓ no national data |
| **Median ED stay, admitted patients**<br>*(arrival to leaving the ED)* | 2014–15: 4 h 16 m<br>2025–26: 6 h 33 m<br>(+53%) | ❓ not found | ❓ not found (CMS measure ED-1b retired) | ❓ no national data |
| **ED congestion (>4 h)** | % of **admitted** patients >4 h:<br>2014–15: 53%<br>2024–25: 70%; 2025–26: 72%<br>(+17 pp) | % of **all** attendances >4 h:<br>2015–16: 8.1%<br>2024–25: 26.1%; 2025–26: 25.1%<br>Major (type 1) A&Es only: 12.1% → 40.7% / 39.1% | % of **all** ED visits with inpatient boarding >4 h:<br>2017: 2.6%<br>2024: 6.2% | ❓ no national data |

The >4 h rows measure different things in each country (admitted patients only, all attendances, or boarding), so they show each country's trend rather than a like-for-like comparison.

## Country Comparison Table: sources

- ✅ checked against a downloaded file or official page
- 🟡 found via search, not downloaded
- ❓ no source found

| Audit Dimension | Australia | United Kingdom | United States | Switzerland |
| --- | --- | --- | --- | --- |
| **Health spend per person** | ✅ OECD SHA, `USD_PPP_PS`, total, constant 2020 prices, rebased to 2025 using the 2025 current-price value [^sha]. File `intl/OECD_SHA_health-expenditure_AUS-GBR-USA-CHE.csv`<br>✅ AIHW HEA 2024–25 Table 3 (see `reference-table.md`) | ✅ OECD SHA (same) | ✅ OECD SHA (same) | ✅ OECD SHA (same) |
| **Government share** | ✅ OECD SHA, `PT_EXP_HLTH`, HF1 [^sha]<br>✅ AIHW Table 10a | ✅ OECD SHA HF1 | ✅ OECD SHA HF1 and HF11<br>🟡 CMS NHE 2024: federal 31.3% + state/local ~16% ≈ 47.6% ([CMS NHE fact sheet](https://www.cms.gov/data-research/statistics-trends-and-reports/national-health-expenditure-data/nhe-fact-sheet), [AMA](https://www.ama-assn.org/system/files/prp-national-health-expenditures-increased-healthcare-utilization.pdf)) | ✅ OECD SHA HF1 |
| **Doctors per 100k** | ✅ OECD `DF_PHYS`, practising, per 1,000 × 100 [^phys]. File `intl/OECD_physicians_AUS-GBR-USA-CHE.csv`<br>✅ AIHW Health workforce | ✅ OECD `DF_PHYS` | ✅ OECD `DF_PHYS` (latest 2022) | ✅ OECD `DF_PHYS` |
| **Nurses per 100k** | ✅ OECD `DF_NURSE`, practising, all nurses [^nurse]. File `intl/OECD_nurses_AUS-GBR-USA-CHE.csv` | ✅ OECD `DF_NURSE`, practising | ✅ OECD `DF_NURSE`, **professionally active** (no "practising" series for the US) | ✅ OECD `DF_NURSE`, practising |
| **Hospital beds per 1,000** | ✅ OECD `DF_HOSP_REAC`, total beds [^beds]. File `intl/OECD_hospital-resources_AUS-GBR-USA-CHE.csv`<br>✅ AIHW Hospital resources 2015–16 and 2024–25 | ✅ OECD `DF_HOSP_REAC` | ✅ OECD `DF_HOSP_REAC` (latest 2022) | ✅ OECD `DF_HOSP_REAC` |
| **Median ED wait** | ✅ AIHW ED care 2014–15 Table 5.1 (PDF p.55); ED care 2025–26 Table 5.1 | 🟡 NHS Digital, *Provisional A&E Quality Indicators*, monthly 2015 (e.g. [April 2015](https://www.gov.uk/government/statistics/accident-and-emergency-quality-indicators-for-england-provisional-april-2015)); NHS Digital blocks automated download<br>❓ 2025 | ✅ 2022: CDC NHAMCS 2022 ED tables, Table 3 ([PDF](https://www.cdc.gov/nchs/data/nhamcs/web_tables/2022-nhamcs-ed-web-tables.pdf)); file `intl/CDC-2022-nhamcs-ed-web-tables.pdf`<br>🟡 2015: [ACEP release citing NHAMCS 2015](https://www.emergencyphysicians.org/press-releases/2018/4-23-2018--only-5.5-percent-of-emergency-visits-are-nonurgent-and-wait-times-continue-to-improve-cdc-says); CDC's 2015 PDF link is dead | ❓ No national data. Single-hospital studies only, e.g. Aarau: median time to treatment 72 min ([SMW](https://smw.ch/index.php/smw/article/view/3339)) |
| **Median ED stay, admitted** | ✅ AIHW ED care 2014–15 Table 6.1 (PDF p.64); ED care 2025–26 Table S6.1 | ❓ | ❓ CMS ED-1b ([definition](https://ecqi.healthit.gov/system/files/ecqm/measures/CMS55v7.html)) retired; national values not found | ❓ |
| **ED congestion (>4 h)** | ✅ AIHW MyHospitals extract; ED care 2025–26 Table 6.3 | ✅ NHS England *Quarterly/Annual A&E Time Series*, sheet `Annual Data`, rows 47, 56, 57 ([page](https://www.england.nhs.uk/statistics/statistical-work-areas/ae-waiting-times-and-activity/)); file `intl/NHS-Quarterly-Annual-Time-Series-Sw39Tc-Revised-12.11.26-XLS-178KB-after.xls` | ✅ Sangal et al., *JAMA Health Forum* 2025, "Emergency Care Access Based on a Proposed CMS National Quality Measure" ([PMC11992599](https://pmc.ncbi.nlm.nih.gov/articles/PMC11992599/)); Epic Cosmos, 148.6M ED encounters; shot `intl_US-boarding-4h_JAMA-Health-Forum-PMC11992599_web.png` | ❓ |

[^sha]: `https://sdmx.oecd.org/public/rest/data/OECD.ELS.HD,DSD_SHA@DF_SHA,/AUS+GBR+USA+CHE...........?startPeriod=2014`
[^phys]: `https://sdmx.oecd.org/public/rest/data/OECD.ELS.HD,DSD_HEALTH_EMP_REAC@DF_PHYS,/AUS+GBR+USA+CHE........?startPeriod=2014`
[^nurse]: `https://sdmx.oecd.org/public/rest/data/OECD.ELS.HD,DSD_HEALTH_REAC_EMP@DF_NURSE,/AUS+GBR+USA+CHE........?startPeriod=2014`
[^beds]: `https://sdmx.oecd.org/public/rest/data/OECD.ELS.HD,DSD_HEALTH_REAC_HOSP@DF_HOSP_REAC,/AUS+GBR+USA+CHE........?startPeriod=2014`

## Your research vs sources

| Cell | Your figure | Source | Verdict |
|---|---|---|---|
| Spend, AUS | 6,510 → 8,125 (+24.8%) | 6,423 → 8,171 (+27.2%) | ⚠️ close |
| Spend, UK | 5,765 → 6,765 (+17.3%) | 5,972 → 7,328 (+22.7%) | ❌ |
| Spend, US | 12,480 → 15,145 (+21.3%) | 12,261 → 15,843 (+29.2%) | ❌ |
| Spend, CHE | 9,765 → 11,185 (+14.5%) | 9,115 → 10,634 (+16.7%) | ❌ |
| Govt share, UK | 80.0 → 81.5% | 78.7 → 81.3% | ⚠️ close |
| Govt share, US | 49 → 50% | OECD HF1 82.8 → 83.2%; govt only 27.0 → 27.4%; CMS federal + state 2024 ≈ 47.6% | ❌ no matching series |
| Govt share, CHE | 64 → 68% | 67.6 → 69.2% | ❌ |
| Doctors, UK | 280 → 325 (+16.1%) | 277 → 349 (+26.0%) | ❌ |
| Doctors, US | 255 → 270 | 257 → 271 (2022) | ✅ |
| Doctors, CHE | 415 → 445 | 420 → 466 | ❌ |
| Nurses, UK | 790 → 880 | 791 → 929 | ❌ (2015 ✅) |
| Nurses, US | 1,110 → 1,200 | 1,127 → 1,259 | ⚠️ |
| Nurses, CHE | 1,700 → 1,840 | 1,658 → 1,902 | ❌ |
| Beds, UK | 2.61 → 2.44 | 2.61 → 2.44 | ✅ |
| Beds, US | 2.80 → 2.75 | 2.79 → 2.74 (2022) | ✅ |
| Beds, CHE | 4.58 → 4.43 | 4.73 → 4.20 | ❌ |
| ED wait, UK | 54 → 90–105 min | 2015 ≈ 54 ✅; 2025 no source | ❓ |
| ED wait, US | 18 → 16–22 | 18 (2015) → 16 (2022) | ✅ |
| ED wait, CHE | 21–30 min | no national data; one hospital reports 72 min | ❓ |
| Admitted stay, UK / US / CHE | various | not found | ❓ |
| >4 h, UK | 12% → 45% (all attendances) | all attendances 8.1% → 26.1%; major (type 1) A&Es 12.1% → 40.7% | ❌ |
| >4 h, US | 2.6% → 6.2% | same (2017 → 2024) | ✅ (journal is *JAMA Health Forum*, not *JAMA Network Open*) |
| Ward wait, CHE | <1 h | no source | ❓ |
