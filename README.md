# U.S. Gold Origin Monitor

A public view of U.S. imports of gold doré by declared country of origin and customs district, January 2013 to September 2026, set against the U.S. Geological Survey (USGS) world mine production tables.

Monitor: https://carlosdasilva-research.github.io/gold-origin-monitor/

Author: Carlos Eduardo da Silva, independent researcher. ORCID [0009-0004-6475-9056](https://orcid.org/0009-0004-6475-9056). Contact: silvacaedu202@gmail.com.

## What the monitor does and does not show

The monitor flags import records that may justify a closer look at the customs filings behind them. A flag is a statistical discrepancy between public records. It does not show a false origin declaration, unlawful transit or any crime. A declared customs origin does not necessarily show where the gold was mined, and gold entered under the doré line may be recycled or partly refined metal.

The page is static. It does not update itself from government databases. The last data month is September 2026, and the data were collected on November 26 and 27, 2026.

All results were computed after the data had been seen. They have not been tested on new entries and are not a validated detection method.

## Sources

| Source | What was used | Access |
| --- | --- | --- |
| U.S. Census Bureau, International Trade API, endpoint `timeseries/intltrade/imports/hs` | General imports by country of origin, 10-digit codes under headings 7108, 7112 and 2616; annual 2013 to 2025 and monthly by customs district, January 2013 to September 2026 | November 26, 2026 |
| U.S. Geological Survey, Minerals Yearbook, Gold | World mine production tables, 2016, 2020 and 2022 editions (2016 edition for 2013 to 2015, 2020 edition for 2016 and 2017, 2022 edition for 2018 to 2022) | Transcribed from the published PDFs |
| UN Comtrade public preview | Gold imports and exports declared by selected reporting countries, 2013 to 2024 (heading 7108 and code 7112.91 were downloaded; the calculations use heading 7108 only) | November 27, 2026 (01:32 to 01:37 UTC) |

## Units and codes

- Doré is HTS 7108.12.1020. The Census Bureau records it in grams of gold content, not the gross weight of the bars. The monitor shows kilograms.
- Mine-type gold, used in the producing-country comparison, is doré, refined bullion (7108.12.1013 and 7108.12.1017) and the gold-content lines of heading 2616.
- Values are Census customs values (general imports), which leave out freight and insurance.

## Method

**Origins without recorded mine production.** The test set holds the 31 origins credited with doré in 2013 to 2025 that are absent from the USGS world production tables for 2013 to 2022 and are not footnoted there as possible producers. An origin is a candidate for review if it shows at least 1 kg of doré in each of two consecutive years. This threshold was set after the data were seen. Fourteen origins pass it. Absence from the USGS tables is a lack of recorded production, not proof that nothing was mined.

The 14 candidates account for 2.6 percent of U.S. doré imports by weight in 2013 to 2025. The figure uses general imports, measures gold content, takes as its base all doré entries under 7108.12.1020 from every origin, and keeps possible double entries.

**Producing countries.** For countries that mine gold, U.S. imports of mine-type gold are set against the mine production the USGS records for the country, plus the gold the country itself declares importing in UN Comtrade. Own imports are estimated from the declared trade value at a fixed price of US$1,000 per troy ounce (31.1034768 grams): kilograms = value / 1,000 × 31.1034768 / 1,000. The price is below the annual average gold price in every year from 2013 to 2024, so it tends to overstate own imports and enlarge the denominator, which makes a flag harder to reach. It is not a strict upper bound, because declared values can reflect purity, composition and valuation practices that differ from the market price. The price was fixed during the analysis, after the data had been seen, and is recorded in the retrospectively registered protocol. Years of estimated USGS production are left out. A flag means imports matched or exceeded that sum in two or more consecutive years. Screening covered all producers for 2016 to 2020 and only Latin America and the Caribbean for 2013 to 2015 and 2021 to 2022.

**Missing records.** In the main reading, a year with no UN Comtrade import record for the country counts as missing, not as zero, and breaks a run of flagged years. An alternative reading, set after the data were seen, counts such a year as zero when the country reported other trade that year. The Honduras, Nicaragua and Uruguay flags hold under the main reading. Ecuador is flagged only under the alternative reading, and Venezuela stays open under both. The script labels Ecuador and Venezuela "not flagged after own imports" under the main reading; the monitor shows them as open, with the missing years, because the protocol's verdict treats a run broken by an unobserved year as open, not as cleared.

**Limits.** Stocks carried over from earlier years, recycled metal, reporting lags and the gap between fiscal-year production and calendar-year imports can each lift imports above recorded supply. The volume comparison flags a country only when U.S. imports from it reach its whole recorded supply. Honduras is flagged only if refined bullion is counted, and Uruguay reports production on a fiscal year.

## Reproduction

Release [v1.0.0](../../releases/tag/v1.0.0) holds the files used for the version of this work prepared for submission to Homeland Security Today in December 2026: the raw Census and UN Comtrade files, the transcribed USGS tables, the name crosswalk, the H1 eligibility list, a Python script that reproduces the main quantitative results, classifications and monthly series shown in the monitor, its outputs, a reproduction report (24 checks) and SHA-256 hashes. A hash confirms that a file is unchanged; it does not confirm that its content is correct.

To run: `python scripts/reproduce_addendum_B.py` from the package root (Python 3.10 or later, pandas and numpy).

What the package covers:

- Reproduced by the script from the deposited files: the H1 and H2 classifications, every H2 ratio, the H2 reference distribution, the Section 3.2 check and the monthly doré series by origin and district. Selected published values among these are compared in 24 checks in `audit/reproduction_report.csv`.
- Dependent on external documents identified in the package: the H1 eligibility list (31 origins), built from the full USGS world production tables, which are not included.
- Done by hand and documented in the article only: the matching of Census figures with the Miami complaint affidavit (case 1:21-mj-03160) and the Honduras value comparison.
- Not covered by the script: the UN Comtrade mirror and unit checks. The March 2026 Venezuelan entry cited in the article (50 kg of gold content, US$8.15 million, line 7108.12.1017) is in the deposited Census monthly file; the monthly UN Comtrade query that shows the same figures was run through the public preview and its response is not stored in the package.

Two notes on the derived monthly file `outputs/h3_dore_monthly_by_district_kg.csv`. First, it holds both individual customs district rows and national rows labeled `TOTAL FOR ALL DISTRICTS`; these levels must not be added together. Take national totals from the aggregate rows or from the districts, never from both. Second, the quantity column keeps the name `au_g` used in the script, but its values are kilograms of gold content.

The script reproduces the classifications given the recorded H1 eligibility list. That list was built from the full USGS tables, which are not in the package, so checking its completeness requires the cited USGS editions.

## Registered protocol

The indicators follow the author's protocol "Plausibility Indicators for Screening Illicit-Flow Risk: General Protocol and Retrospective Addenda", version 0.9, registered on OSF on November 27, 2026 (osf.io/9sd8f) as a retrospective registration. The registration is under embargo until November 26, 2030. Any change to the method after the registration date is logged as a deviation.

## License

Text and derived data: CC BY 4.0. Chart.js (bundled as `chart.umd.min.js`) is under the MIT License.
