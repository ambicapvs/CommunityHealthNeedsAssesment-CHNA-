# Baltimore City Community Health Needs Assessment (CHNA) 2023–2024: Power BI Analysis

An ETL and data-visualization project that turns the **primary-data findings** of the *2023–2024 Baltimore City Community Health Needs Assessment* (a 139-page PDF report) into structured Excel tables and an interactive **Power BI** dashboard. It compares what **Key Leaders** and **Community Survey** respondents say about health needs, social needs and barriers to care. It ends with recommendations for community partners.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-Data%20Tables-217346?logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

---

## Table of Contents
- [Background](#background)
- [Repository Structure](#repository-structure)
- [Data Sources](#data-sources)
- [ETL Process](#etl-process)
- [Dashboard Pages](#dashboard-pages)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Limitations](#limitations)
- [How to Use](#how-to-use)
- [Acknowledgements](#acknowledgements)

---

## Background

The Baltimore City CHNA was produced by the **CHNA Collaborative**: the Baltimore City Health Department and the city's major health systems (Ascension St. Agnes, Johns Hopkins Health System, LifeBridge Health, MedStar Health, Mercy Medical Center, Mt. Washington Pediatric Hospital and University of Maryland Medical Center).

The report's goal is to identify, quantify and prioritize the greatest health needs of Baltimore City residents (population **573,794**). It uses two kinds of data:

- **Secondary data:** 100+ indicators from sources such as the RWJF County Health Rankings and the CDC.
- **Primary data:** focus groups and surveys of community members and key leaders.

The Collaborative chose three top priorities: **mental health**, **chronic health conditions** and **access to care**.

**This project focuses on the primary data** (Appendix 6 of the report). It extracts the survey figures, makes them analyzable and visualizes where community members and leaders agree or disagree.

| Primary data source | Participants | Collection window |
|---|---|---|
| Key Leader Survey | 33 respondents (nonprofit, government, healthcare, academic, first responders, business) | Sept 5 – Nov 17, 2023 |
| Community Survey | 2,282 respondents (web-based) | — |
| Focus Groups | 33 groups, 300+ participants | Oct 3 – Nov 8, 2023 |

---

## Repository Structure

```
.
├── README.md
├── data/
│   └── Main_Tables_PowerBI.xlsx      # Cleaned tables extracted from the CHNA report
├── dashboard/
│   └── CHNA.pbix                     # Power BI report (6 pages)
├── presentation/
│   └── Baltimore_CHNA.pptx           # Project presentation: ETL, findings, recommendations
└── source/
    └── 2023-2024_Baltimore_City_CHNA.pdf   # Original CHNA report (source document)
```

> Adjust the paths above if you organize the files differently.

---

## Data Sources

**`Main_Tables_PowerBI.xlsx`** has 37 sheets:

| Sheet(s) | Contents |
|---|---|
| `Index` | Lookup of every figure: survey, question, report page number and sheet name |
| `Sheet1` | Baltimore City profile (Ch. 2): population, age, sex, race, ethnicity, language, income, poverty, SNAP, education, employment and insurance, compared with Baltimore County, Maryland and the U.S. |
| **Key Leader Survey** (Figs. A6.1–A6.8) | `Change_3yrs`, `healthneeds_top5`, `socialneeds_top5`, `Morehelp_group`, `Ratings`, `Barriers_KL`, `Health_literate`, `MedCare` |
| **Community Survey** (Figs. A6.10–A6.32) | `DEmographics`, `poor_health`, `HInsurance`, `comm_health_needs`, `SocNeeds_5`, `Barriers_cs`, `HelpNeeded`, `UC_ED`, `MobileTele`, `Kids_visit` |
| **Community Survey breakdowns** | Health needs, social needs, barriers and help needed, each split by **race** (`*_Race`), **gender** (`*_Gen` / `*_Gender`) and **age** (`*_Age`). Each segment includes its sample size (`Segment_N`). |
| `KLvsCS` | Cross-source check: which priority areas the Community Survey, Key Leaders and Focus Groups each flagged, next to the report's top priorities |

Each sheet keeps the original figure number and survey question as a header, so every value can be traced back to the report.

---

## ETL Process

### 1. Extract
- Pulled primary-data findings from the CHNA PDF into Excel with AI assistance (Claude).
- **Spot-checked a sample of extracted values by hand** against the source document.
- Converted charts and graphs in the report into structured tables.

### 2. Transform
- Organized raw extracts into tables and removed unneeded rows and columns.
- Converted text values to numbers and formatted percentages to match the report.
- Renamed tables and column headers for clarity and consistency.
- Applied a consistent color theme across the workbook.

### 3. Load
- Loaded the cleaned tables into Power BI with **Get Data**, importing only the Key Leader and Community Survey tables.
- Checked data types in **Power Query** (percentages stored as numbers).
- Used **flat, report-specific tables** rather than a star schema, because the source data is already aggregated (see [Limitations](#limitations)).

---

## Dashboard Pages

The Power BI report (`CHNA.pbix`) has six pages linked by a page navigator:

| Page | Visuals |
|---|---|
| **Health Needs** | Top 5 health needs: Community Survey (bar) vs. Key Leaders (column); Health literacy (pie) |
| **Social Needs** | Top 5 social needs: Community Survey vs. Key Leaders; Key Leader view of how community health changed over the last 3 years |
| **Barriers** | Barriers to better health: Key Leaders vs. Community Survey (funnel charts) |
| **KL vs CS** | Participant counts per data source; groups that need more help; cross-source priority matrix |
| **Insurance & Access** *(tab named "To-do")* | Health insurance coverage; insurance sign-up; ability to use mobile apps; ranked table of assistance needed |
| **Demographics** | Community Survey respondents by race, ethnicity, gender and age |

<!-- Add dashboard screenshots here, e.g.:
![Health Needs page](images/health_needs.png)
-->

---

## Key Findings

**Top health needs**
- Key Leaders: **Mental health/suicide (66.7%)** and **housing (63.6%)**
- Community Survey: **Addiction/substance use (44%)** and **diabetes (43%)**, followed by high blood pressure

**Top social needs**
- Key Leaders: **access to affordable housing (78.8%)** and **reducing crime/violence (72.7%)**
- Community Survey: **can't afford healthy foods (27%)** and **gun violence (23%)**

**Barriers to care**
- Key Leaders: **basic needs not met (69.7%)** and **out-of-pocket expenses (66.7%)**
- Community Survey: **cost (57%)** and **no health insurance (41%)**

**Access and health literacy**
- 91% of Key Leaders say their community typically seeks care through the **emergency department**.
- 72% of Key Leaders say residents are **not health literate**.
- 86.9% of Community Survey respondents have health insurance.

**Groups needing more help (Key Leaders):** Black/African American community (72.7%), people in poverty (60.6%), people experiencing homelessness, the Hispanic/Latino community, and children and youth.

**Cross-source agreement:** All three primary sources flagged **access to care, behavioral/mental health, food insecurity, housing, and transportation**.

---

## Recommendations

| Need identified | Suggested partners / solutions |
|---|---|
| Help with co-pays, deductibles, prescriptions and medical equipment | Hospital financial counseling, patient-assistance programs, Medicaid, faith organizations |
| Help getting insurance, finding a doctor and coordinating care | Workshops on insurance and benefits, medication management education, navigation support |
| Access to healthy food, safe places to exercise, and transportation | Maryland Food Bank, Parks & Rec, YMCA and community centers, vouchers or ride credits |

Further solutions by source: behavioral health and housing navigation, health literacy campaigns, targeted outreach to Black/African American residents, Medicaid enrollment help, a capped financial assistance fund, food security partnerships, and Spanish-language navigation for Hispanic residents.

---

## Limitations

- **Data modeling constraints:** The source data is aggregated survey percentages, not transactional records, so a star schema wasn't feasible. The model uses flat, report-specific tables instead.
- **No extractable focus group data:** The focus group findings in the report are narrative only. They are used as qualitative context and are not part of the dataset.
- **Data skew:** Respondents are unevenly distributed. For example, 72.1% of Community Survey respondents identify as women, so some groups are over- or under-represented.
- **AI-assisted extraction:** Values were extracted with AI help and spot-checked, not fully re-verified. Use the `Index` sheet to check any figure against the source page.

---

## How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
3. Open `dashboard/CHNA.pbix`.
4. If the report asks for the data source, go to **Transform data → Data source settings** and point it to `data/Main_Tables_PowerBI.xlsx`. Then click **Refresh**.

---

## Acknowledgements

- Source data: *2023–2024 Baltimore City Community Health Needs Assessment*, CHNA Collaborative and the Baltimore City Health Department. All survey figures belong to the original report. This project only restructures and visualizes them.
- Built with Microsoft Excel, Power BI and Power Query.
