Nigeria Banking and Macroeconomic Risk Monitoring (Excel)

A portfolio project built only in Microsoft Excel. It investigates how Nigerian inflation, interest rates, exchange rates, reserves and credit moved between 2006 and 2026, and what those movements could mean for banks and financial institutions.

Audience: a bank risk committee. All findings describe the banking sector as a whole, not individual banks.

Dashboard

Business questions
Is monetary policy tight or loose relative to inflation?
Is interbank funding under strain?
What is happening to bank lending margins?
How fast is the naira losing value, and is the FX market stressed?
How strong is the external buffer (reserves)?
Is credit growing fast, and did bank health follow?
How did bank asset quality and capital move with the macro environment?
Data sources
Source	Dataset	Frequency	Coverage used
Central Bank of Nigeria (CBN)	Inflation	Monthly	Jan 2003 to Sep 2026
CBN	Money Market Indicators (policy rate, treasury bill, deposit and lending rates)	Monthly	Jan 2006 to Sep 2026
CBN	Crude Oil	Monthly	Jan 2006 to Sep 2026
CBN	Monthly Average Exchange Rates	Monthly	Jan 2004 to Apr 2021
CBN	Money and Credit Statistics	Monthly	Jan 1993 to Sep 2026
CBN	Movement in Foreign Reserves	Daily	Apr 2006 to Oct 2026
CBN	Inter-bank Rates	Daily	Aug 2001 to Oct 2026
World Bank (original source: IMF)	Bank nonperforming loans to gross loans (FB.AST.NPER.ZS)	Annual	2007 to 2025
World Bank (original source: IMF)	Bank capital to assets ratio (FB.BNK.CAPA.ZS)	Annual	2007 to 2025
World Bank	Domestic credit to private sector (% of GDP) (FS.AST.PRVT.GD.ZS)	Annual	to 2023
World Bank	GDP growth (annual %)	Annual	to 2025
World Bank (original source: IMF)	Official exchange rate, period average (PA.NUS.FCRF)	Annual	to 2025

CBN data: https://www.cbn.gov.ng/rates/index.html. World Bank data: https://data.worldbank.org. Download dates and URLs are recorded in 03_documentation/Source_Log.xlsx. Please check each provider's terms of use before redistributing the raw data.

Approach
Inspect every raw file before changing anything (layout, headers, units, ranges, missing-value markers, how values are stored).
Clean in Excel, never touching the raw copies. Every issue and decision is recorded in the Cleaning_Log sheet (43 entries).
Build two master tables with lookup formulas (INDEX/MATCH, AVERAGEIFS): MASTER_Monthly (249 months) and MASTER_Annual (2007 to 2025). Daily reserves and interbank rates are averaged to months.
Define KPIs (real policy rate, OBB spread, lending-deposit spread, depreciation, BDC premium, reserves growth, private credit growth) in KPI_Definitions.
Analyse: trend charts, a PivotTable of yearly averages with conditional formatting, and correlation analysis with period splits and a sensitivity test.
Present: an interactive dashboard (PivotChart and slicers) and a written risk interpretation in Insights_Risk.
Workbook structure
Sheet group	Purpose
README, Data_Dictionary, Cleaning_Log, KPI_Definitions	Documentation
RAW_*	Untouched copies of the source data
CLEAN_*	Cleaned data, one sheet per source
MASTER_Monthly, MASTER_Annual	Analysis tables
Trend_Summary, PIVOT_Year, CORRELATION, Annual_ex2009_10	Analysis
CHARTS, DASH_DATA, DASHBOARD	Dashboard
Insights_Risk	Risk interpretation
Key findings
Real returns. The real policy rate (policy rate minus headline inflation) was negative in all 48 months of 2021 to 2024, reaching -7.30 points in Dec 2024 (policy rate 27.50%, inflation 34.80%). Prime lending and 12-month deposit rates were also below inflation throughout.
Interbank liquidity. The overnight (OBB) rate averaged 44.33% in Apr 2017, against a policy rate that never exceeded 27.50%. The 2017 average gap to the policy rate (10.3 points) is the widest of any year from 2006 to 2024.
Bank health. The NPL ratio reached 37.25% in 2009 and the capital-to-assets ratio fell to 1.49% in 2010. NPL was back to 3.71% by 2012 and reads 8.12% in 2025.
External buffer. Gross reserves ranged from USD 24.10bn (Oct 2016) to USD 62.16bn (Sep 2008) and are only moderately linked to oil price changes (correlation 0.36 on 12-month changes).
Unstable relationships. The correlation between inflation and the policy rate was -0.38 in 2006 to 2015 and +0.88 in 2016 to 2024, so one number for the whole period misleads. Annual bank-health correlations change sign when 2009 and 2010 are removed.
Limitations
CPI break. The base year of the Nigerian CPI changed in Jan 2025. Inflation before and after is not directly comparable, so trend and correlation work uses the old series (to Dec 2024). The Jan 2025 figure in the CBN file (27.61) differs from the NBS-published rebased figure (24.48); this is unresolved and logged.
Exchange-rate coverage. The CBN exchange-rate file ends in Apr 2021, so monthly exchange-rate KPIs stop there. The annual official rate (World Bank) continues to 2025.
Small annual sample. Bank-health results rest on 17 to 19 annual points, and two crisis years (2009 and 2010) dominate them.
Association, not cause. Correlations describe how series moved together. They do not show what caused what.
System-wide data. Nothing here describes an individual bank. The capital-to-assets ratio is not the regulatory capital adequacy ratio.
Units. The crude oil and money and credit files do not state units.
Data issues. Some interbank and reserves records were removed or cleared (duplicates, entries that contradict their own stated range, unreadable values). Every case is in the Cleaning_Log.
Skills demonstrated

Data sourcing and documentation, raw-data inspection, data cleaning and validation, INDEX/MATCH, AVERAGEIFS, COUNTIFS, CORREL, text functions (LEFT, MID, SUBSTITUTE, VALUE), PivotTables and PivotCharts, slicers, conditional formatting, chart design, correlation analysis with sensitivity testing, and writing risk interpretations with stated limits.

Repository structure
nigeria-banking-macro-risk-excel/
├── README.md
├── 02_workbook/
│   └── Nigeria_Banking_Macro_Risk.xlsx
├── 03_documentation/
│   ├── Source_Log.xlsx
│   ├── Data_Dictionary.md   (optional export)
│   └── methodology notes
├── 04_screenshots/
│   └── dashboard.png
└── 01_raw_data/             (only if the providers' terms allow)
How to use

Open 02_workbook/Nigeria_Banking_Macro_Risk.xlsx in Excel. Go to the DASHBOARD sheet. Use the CPI_Series slicer to choose Old (2009 base) and the Year slicer to choose years. Read Insights_Risk for the interpretation.

Author

Awolala Emmanuel Oluwasegun | Data Analyst | (https://www.linkedin.com/in/emmanuel-awolala-6a332b291/) | emmanuelawolala16@gmail.com
