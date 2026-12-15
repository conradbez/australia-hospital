# Comparison of countries: change from 2015 to 2025

- Cells without a figure I could back up are shown as —.
- `e` = OECD estimate, `p` = OECD provisional.
- Workforce rows are full-time equivalent (FTE), not headcount. The "all employed" doctors row uses each country's own FTE series (only Australia and Switzerland publish one); Swiss FTE is based on a longer \~50-hour week, so it understates Swiss doctor hours relative to Australia's 40-hour FTE. The "hospital" rows use OECD hospital-employment FTE, which leaves out doctors and nurses working outside hospitals (GPs, community nurses).
- Source files are in `refrences/` and `refrences/intl/`. Full source details are in [country-comparison-table.md](country-comparison-table.md).

| Audit Dimension | Australia | United Kingdom | United States | Switzerland |
| --- | --- | --- | --- | --- |
| **Doctors, all employed FTE per 100k** *(clinical + admin, research, teaching; national FTE definitions)* | **+14.8%**<br>2015: 392 → 2024: 450<br>FTE = 40 hrs/week<br>*Src: [AIHW 2015][aihw-mp15], [AIHW health workforce][aihw-wf]* | — | — | **+7.9%**<br>2015: 380 → 2024: 410<br>FTE = 10 half-days (\~50 hrs/week)<br>*Src: [FMH 2016 (2015 figure)][fmh16], [FMH 2024][fmh24]* |
| **Hospital doctors, FTE per 100k** *(full-time equivalent, hospital-employed)* | **+34.9%**<br>2015: 192 → 2023: 259<br>Series break in 2017; 2017–2023 alone: +16.7% (222 → 259)<br>*Src: [OECD hospital employment][hosp-emp]* | **+16.4%**<br>2015: 189 → 2024: 220 (OECD estimates)<br>*Src: [OECD hospital employment][hosp-emp]* | **+14.9%**<br>2015: 87 → 2022: 100<br>Low because most US doctors are not hospital employees<br>*Src: [OECD hospital employment][hosp-emp]* | **+21.4%**<br>2015: 248 → 2024: 301<br>*Src: [OECD hospital employment][hosp-emp]* |
| **Hospital nurses & midwives, FTE per 100k** *(professional, hospital-employed)* | **+19.1%**<br>2015: 773 → 2023: 921<br>*Src: [OECD hospital employment][hosp-emp]* | **+6.6%**<br>2015: 560 → 2024: 597 (OECD estimates)<br>*Src: [OECD hospital employment][hosp-emp]* | **+8.6%**<br>2015: 479 → 2022: 520<br>*Src: [OECD hospital employment][hosp-emp]* | **+1.7%**<br>2015: 573 → 2024: 583<br>*Src: [OECD hospital employment][hosp-emp]* |
| **Hospital beds per 1,000** | **−2.0%**<br>Public only: 2015–16: 2.56 → 2024–25: 2.51<br>*Src: [AIHW 2015–16 Table 2.11][hr15], [AIHW 2024–25 Table 4.5][hr25]* | **−6.5%**<br>2015: 2.61 → 2024: 2.44<br>*Src: [OECD][beds]* | **−1.8%**<br>2015: 2.79 → 2022: 2.74<br>*Src: [OECD][beds]* | **−11.2%**<br>2015: 4.73 → 2024: 4.20<br>*Src: [OECD][beds]* |
| **Median ED stay, admitted patients** *(arrival to leaving the ED)* | **+53%**<br>2014–15: 4 h 16 m → 2025–26: 6 h 33 m<br>*Src: [AIHW ED 2014–15 Table 6.1][ed15s], [AIHW ED 2025–26 Table S6.1][ed26]* | — | — | — |
| **ED stays >4 h** | **+17 pp**<br>Admitted patients: 2014–15: 53% → 2024–25: 70%; 72% in 2025–26<br>*Src: [AIHW MyHospitals][myh], [AIHW ED 2025–26 Table 6.3][ed26]* | **+18 pp**<br>All attendances: 2015–16: 8.1% → 2024–25: 26.1%. Major (type 1) A&Es only: 12.1% → 40.7%.<br>*Src: [NHS England A&E time series][nhs]* | **+3.6 pp**<br>Boarding >4 h, all ED visits: 2017: 2.6% → 2024: 6.2%<br>*Src: [Sangal et al., JAMA Health Forum 2025][jhf]* | — |
| **Health spend per person**<br>*(USD PPP, 2025 prices)* | **+27.2%**<br>2015: $6,423 → 2025: $8,171 e<br>*Src: [OECD SHA][sha]* | **+22.7%**<br>2015: $5,972 → 2025: $7,328 p<br>*Src: [OECD SHA][sha]* | **+29.2%**<br>2015: $12,261 → 2025: $15,843 e<br>*Src: [OECD SHA][sha]* | **+16.7%**<br>2015: $9,115 → 2025: $10,634 p<br>*Src: [OECD SHA][sha]* |
| **Government share of spending** | **+4.3 pp**<br>2015: 68.8% → 2025: 73.1% e<br>*Src: [OECD SHA][sha], HF1* | **+2.6 pp**<br>2015: 78.7% → 2025: 81.3% p<br>*Src: [OECD SHA][sha], HF1* | **+0.3 pp**<br>2015: 50.2% → 2024: 50.5%<br>*Src: [OECD SHA][sha], HF11 + HF121 (government schemes + Medicare)* | **+1.6 pp**<br>2015: 67.6% → 2025: 69.2% p, incl. mandatory basic insurance<br>*Src: [OECD SHA][sha], HF1* |

The >4 h row measures something different in each country (admitted patients only, all attendances, or boarding), so it shows each country's trend rather than a like-for-like comparison.

[sha]: https://sdmx.oecd.org/public/rest/data/OECD.ELS.HD,DSD_SHA@DF_SHA,/AUS+GBR+USA+CHE...........?startPeriod=2014
[aihw-mp15]: https://www.aihw.gov.au/reports/workforce/medical-practitioners-workforce-2015/contents/summary
[aihw-wf]: https://www.aihw.gov.au/reports/workforce/health-workforce#:~:text=from%203.9%20to%204.5
[fmh16]: https://saez.ch/article/doi/bms.2017.05522/
[fmh24]: https://www.fmh.ch/politik-medien/schweizerische-aerztezeitung/ausgabe-11-12/fmh-aerztestatistik.cfm
[hosp-emp]: https://sdmx.oecd.org/public/rest/data/OECD.ELS.HD,DSD_HEALTH_REAC_EMP@DF_HOSP_EMP,/all?startPeriod=2014
[beds]: https://sdmx.oecd.org/public/rest/data/OECD.ELS.HD,DSD_HEALTH_REAC_HOSP@DF_HOSP_REAC,/AUS+GBR+USA+CHE........?startPeriod=2014
[hr15]: https://www.aihw.gov.au/getContentAsset/d37a56cb-dc6b-4b28-a52f-8e00f606ce67/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/21035.pdf?language=en-AU&inline=true#page=31
[hr25]: https://www.aihw.gov.au/getContentAsset/5a04c9a2-166c-4624-b735-bc9152b54ded/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/Hospital-resources-2024-25-Tables.xlsx
[ed15s]: https://www.aihw.gov.au/getContentAsset/0fd096e0-b481-4f92-bfe8-98d72f9c8719/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/19527_1.pdf?language=en-AU&inline=true#page=64
[ed26]: https://www.aihw.gov.au/getcontentasset/8d93fcde-b284-4f30-a5d3-980c29cf6731/dfc3d011-8f63-43f6-9ed8-4b444333a1d0/emergency-department-care-2025-26.xlsx
[myh]: https://myhospitalsapi.aihw.gov.au/api/v1/measure-downloads/myh-ed
[nhs]: https://www.england.nhs.uk/statistics/statistical-work-areas/ae-waiting-times-and-activity/
[jhf]: https://pmc.ncbi.nlm.nih.gov/articles/PMC11992599/
