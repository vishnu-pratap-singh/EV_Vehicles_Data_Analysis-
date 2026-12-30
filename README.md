# ⚡ Electric Vehicle (EV) Market Analysis Dashboard

> **Transforming Electric Vehicle Registration Data into Actionable Business Intelligence.**

An interactive Tableau dashboard designed to analyze EV market distribution, vehicle adoption patterns, CAFV eligibility, manufacturer performance, model popularity, and geographical trends.

![Tableau](https://img.shields.io/badge/Visualization-Tableau-E97627?logo=tableau&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Domain-Data%20Analytics-blue)
![Business Intelligence](https://img.shields.io/badge/Focus-Business%20Intelligence-green)
![GitHub](https://img.shields.io/badge/Platform-GitHub-black?logo=github)

---
### DOWNLOAD DATASET AND PROJECT 
https://drive.google.com/file/d/1Wab7zAU7vQYGwYMd_v6j1EyB7Z4bUqPs/view?usp=drive_link

## 1. Project Overview

The **Electric Vehicle (EV) Market Analysis Dashboard** focuses on analyzing electric vehicle registration data to understand EV adoption patterns, market distribution, manufacturer performance, and geographical trends.

The primary objective is to transform raw vehicle registration data into meaningful business insights through interactive data visualization.

The dashboard enables stakeholders to explore:

- Overall electric vehicle distribution.
- Battery Electric Vehicles (BEV) versus Plug-in Hybrid Electric Vehicles (PHEV).
- Clean Alternative Fuel Vehicle (CAFV) eligibility.
- Manufacturer-wise and model-wise vehicle distribution.
- Model-year registration trends.
- State-wise geographical distribution.
- Unusual observations and potential data outliers.

Interactive slicers allow users to dynamically filter the dashboard by CAFV eligibility, vehicle type, model, and state.

**Business Value:** The dashboard provides a consolidated analytical view that can support market research, manufacturer benchmarking, regional exploration, and strategic EV market assessment.

## 2. Business Problem Statement

The electric vehicle industry is evolving, and understanding vehicle adoption patterns is important for manufacturers, dealers, policymakers, and infrastructure planners.

However, analyzing vehicle registration data presents several challenges:

1. **Market Adoption:** Understanding the distribution of registered electric vehicles.
2. **Geographical Distribution:** Identifying states and regions with higher concentrations of EV registrations.
3. **Vehicle Classification:** Comparing BEV and PHEV adoption patterns.
4. **CAFV Eligibility:** Understanding the distribution of eligible, not-eligible, and unknown vehicles.
5. **Manufacturer Performance:** Identifying manufacturers with significant representation in the dataset.
6. **Model Analysis:** Understanding which vehicle models appear most frequently.
7. **Trend Analysis:** Identifying model-year patterns and unusual observations.

An interactive Tableau dashboard addresses these challenges by allowing stakeholders to explore multiple analytical dimensions in a single environment.

## 3. Project Storytelling – STAR Method

### Situation

The growing electric vehicle market requires structured analysis to understand vehicle adoption, geographical distribution, manufacturer performance, and vehicle technology preferences.

The available registration data contains multiple dimensions, making it necessary to develop a consolidated analytical solution.

### Task

The objective was to develop an interactive dashboard that would:

- Analyze overall EV registrations.
- Compare BEV and PHEV populations.
- Evaluate CAFV eligibility distribution.
- Identify prominent manufacturers and vehicle models.
- Examine model-year trends.
- Understand geographical distribution across states.
- Identify unusual patterns requiring further investigation.

### Action

Developed an interactive Tableau dashboard containing:

- KPI cards for overall EV metrics.
- Model-year trend analysis.
- State-wise geographical visualization.
- Manufacturer-wise vehicle distribution.
- CAFV eligibility analysis.
- Top vehicle models analysis.
- Interactive filters for CAFV eligibility, vehicle type, model, and state.

The dashboard combines summary-level KPIs with detailed visualizations to support both high-level monitoring and focused exploratory analysis.

### Result

The dashboard provides an integrated view of EV registration patterns and supports segment-level exploration.

Key observations include:

- An approximately 37.1K vehicle peak in model year 2023 in the overall dashboard view.
- Visible geographical concentration in the western United States, particularly Washington.
- Tesla Model Y appearing prominently in model-level analysis.
- Distinct distributions across CAFV eligibility categories.
- Independent exploration of BEV and PHEV populations.

These observations provide a foundation for further market investigation and business analysis.

---

# 4. Dashboard Preview & Analysis

## 4.1 Overall EV Market Analysis

<img width="1592" height="836" alt="overall" src="https://github.com/user-attachments/assets/82a4490d-4836-476e-bb11-1abcc3c66c25" />



`Screenshots/overall-dashboard.png`

### Dashboard Overview

The overall dashboard provides a consolidated view of the electric vehicle registration dataset across all CAFV eligibility categories.

It includes:

- Average electric range.
- Total electric vehicles.
- Total BEV vehicles.
- Total PHEV vehicles.
- Total vehicles by model year.
- State-wise vehicle distribution.
- Top 10 manufacturers.
- CAFV eligibility distribution.
- Top 10 vehicle models.

### Analytical Questions

- What is the overall EV population represented in the dataset?
- How are BEVs and PHEVs distributed?
- Which manufacturers and models have higher representation?
- Which model years show unusual registration patterns?
- How are vehicles geographically distributed?

### Stakeholder Learnings

The overview provides a baseline for understanding the dataset and identifying segments that require further investigation.

### Business Insight

The model-year visualization highlights approximately **37.1K vehicles in 2023**, representing a notable peak in the displayed distribution.

Further validation is required to understand the reason behind this observation.

## 4.2 CAFV Eligible Vehicle Analysis



<img width="1592" height="834" alt="cafv eligible" src="https://github.com/user-attachments/assets/c29596f9-7b28-4900-b54e-1cfad08adc9b" />


### Dashboard Overview

This view focuses exclusively on vehicles classified as CAFV Eligible.

It allows users to analyze:

- Eligible vehicle distribution.
- Manufacturer-wise registrations.
- Model-wise registrations.
- Model-year trends.
- State-wise geographical distribution.
- BEV and PHEV representation.

### Analytical Questions

- Which manufacturers appear most frequently among eligible vehicles?
- Which models have higher representation?
- How does eligibility distribution vary across model years?
- Which states have greater concentrations of eligible vehicles?

### Stakeholder Learnings

This segment helps stakeholders understand the characteristics of vehicles classified as CAFV Eligible.

### Business Insight

CAFV segmentation provides a useful perspective for evaluating the composition of the eligible vehicle population and exploring its distribution across manufacturers, models, and geographical regions.

## 4.3 CAFV Not Eligible Vehicle Analysis

<img width="1592" height="834" alt="cafv not eligible" src="https://github.com/user-attachments/assets/ee223bc8-1e12-4608-9665-1ea9701a3422" />


`Screenshots/cafv-not-eligible.png`

### Dashboard Overview

This dashboard view analyzes vehicles classified as CAFV Not Eligible.

The visualization provides insights into:

- Vehicle manufacturers.
- Popular vehicle models.
- Model-year distribution.
- State-wise vehicle registrations.
- BEV and PHEV characteristics.

### Analytical Questions

- Which manufacturers have greater representation in this segment?
- Which models appear frequently?
- How does the segment vary geographically?
- How does its distribution compare with eligible vehicles?

### Stakeholder Learnings

The filtered dashboard allows users to understand the characteristics of vehicles that do not meet the recorded CAFV eligibility classification.

### Business Insight

Comparing eligible and not-eligible segments can help analysts investigate differences in vehicle composition and understand the distribution of eligibility classifications.

A not-eligible classification should not automatically be interpreted as poor vehicle performance or low consumer demand.

## 4.4 CAFV Unknown Vehicle Analysis

<img width="1579" height="796" alt="CAFV STATUS UNKNOWN" src="https://github.com/user-attachments/assets/a25f73cf-ad3e-49d2-a354-e08e5540ba25" />




### Dashboard Overview

This view focuses on vehicles whose CAFV eligibility is classified as Unknown.

The dashboard helps analyze:

- Unknown eligibility records.
- Manufacturer distribution.
- Model-wise distribution.
- Model-year trends.
- State-wise distribution.
- Vehicle-type representation.

### Analytical Questions

- How are unknown eligibility records distributed?
- Which manufacturers and models appear in this segment?
- Are unknown records concentrated in particular model years?
- How does geographical distribution vary?

### Stakeholder Learnings

The Unknown category is important because it distinguishes records without an established eligibility classification from vehicles that are explicitly eligible or not eligible.

### Business Insight

Unknown classifications can affect eligibility analysis and should be investigated separately.

Potential areas for further investigation include missing source attributes, incomplete records, and eligibility classification rules.

Preserving Unknown as a separate category improves analytical transparency.

## 4.5 PHEV Analysis

<img width="1582" height="814" alt="phev" src="https://github.com/user-attachments/assets/1e478975-9871-46bf-9018-7f68ae61ede5" />




### Dashboard Overview

This view analyzes Plug-in Hybrid Electric Vehicles.

PHEVs combine an electric motor and rechargeable battery with an internal combustion engine.

The dashboard provides insights into:

- PHEV registration distribution.
- Manufacturer performance.
- Model popularity.
- Model-year trends.
- Geographical distribution.
- CAFV eligibility.

### Analytical Questions

- Which manufacturers have greater PHEV representation?
- Which PHEV models appear frequently?
- How does PHEV distribution change across model years?
- Which states have higher recorded PHEV concentrations?

### Stakeholder Learnings

The PHEV view helps stakeholders independently understand the plug-in hybrid vehicle segment.

### Business Insight

PHEV analysis provides a foundation for comparing hybrid-electric vehicle adoption with fully electric vehicle adoption.

Comparisons should use consistent filters and denominators.

## 4.6 BEV Analysis

<img width="1558" height="793" alt="BEV" src="https://github.com/user-attachments/assets/457df686-862e-4cbf-975d-c9d249ca7bbb" />




### Dashboard Overview

This view focuses on Battery Electric Vehicles.

BEVs operate entirely using electricity stored in rechargeable batteries and do not use an internal combustion engine for propulsion.

The dashboard analyzes:

- BEV vehicle distribution.
- Manufacturer-wise registrations.
- Model-wise registrations.
- Model-year trends.
- State-wise geographical distribution.
- CAFV eligibility.

### Analytical Questions

- Which manufacturers have higher BEV representation?
- Which BEV models appear frequently?
- How does BEV distribution change across model years?
- Which geographical areas have higher BEV concentrations?

### Stakeholder Learnings

The dashboard provides a focused understanding of the fully electric vehicle segment and allows comparisons with PHEV characteristics.

### Business Insight

BEV analysis can help manufacturers, dealers, and infrastructure planners investigate vehicle adoption patterns and identify geographical areas for further market research.

---

# 5. Key Performance Indicators (KPIs)

The dashboard uses KPI measures to summarize the electric vehicle population and provide a foundation for segment-level analysis.

| KPI | Business Meaning | Business Importance |
|---|---|---|
| Total Electric Vehicles | Total number of EV records in the selected dataset. | Establishes the overall population being analyzed. |
| Total BEV Vehicles | Number of Battery Electric Vehicles. | Measures the fully electric vehicle segment. |
| Total PHEV Vehicles | Number of Plug-in Hybrid Electric Vehicles. | Measures the plug-in hybrid segment. |
| CAFV Eligible Vehicles | Vehicles classified as CAFV Eligible. | Helps evaluate the eligible vehicle population. |
| CAFV Not Eligible Vehicles | Vehicles classified as CAFV Not Eligible. | Supports eligibility comparison. |
| CAFV Unknown Vehicles | Vehicles with unknown eligibility classification. | Highlights classification uncertainty and data completeness. |
| EV Adoption by State | Vehicle distribution across states. | Helps identify geographical concentrations. |
| Top Vehicle Manufacturers | Manufacturer-wise vehicle counts. | Identifies manufacturers with greater representation. |
| Top Vehicle Models | Model-wise vehicle counts. | Highlights prominent vehicle models. |
| EV Distribution by Model Year | Vehicle counts across model years. | Helps identify temporal patterns and unusual observations. |
| Average Electric Range | Average electric range in the selected population. | Supports comparison of vehicle range characteristics. |

*Note: KPI values are dynamic and depend on the selected dashboard filters.*

---

# 6. Tools & Technologies

| Technology | Purpose |
|---|---|
| Tableau | Interactive dashboard development and data visualization. |
| GitHub | Project documentation and version control. |





# 7. Analytical Methodology

The project follows an analytical workflow designed to transform raw EV registration data into meaningful business insights.

### Step 1: Data Understanding

Understand the dataset structure, business context, available fields, and analytical objectives.

### Step 2: Data Inspection

Examine the dataset for:

- Data types.
- Missing values.
- Duplicate records.
- Category consistency.
- Model-year distribution.
- Manufacturer and model information.

### Step 3: Data Cleaning

Review data quality and address inconsistent or invalid values according to the source data and implemented cleaning rules.

### Step 4: Data Transformation

Prepare relevant analytical dimensions such as:

- Vehicle type.
- CAFV eligibility.
- Manufacturer.
- Vehicle model.
- Model year.
- State.

### Step 5: Missing and Unknown Value Handling

Maintain Unknown CAFV eligibility as a separate category instead of combining it with Eligible or Not Eligible.

### Step 6: KPI Development

Develop the summary measures required for vehicle counts, vehicle-type distribution, eligibility analysis, and average electric range.

### Step 7: Data Modelling

Establish the required analytical structure and aggregation behavior for the dashboard.

### Step 8: Dashboard Development

Create interactive visualizations, including:

- KPI cards.
- Area/line chart.
- Geographical map.
- Manufacturer bar chart.
- CAFV eligibility donut chart.
- Vehicle model detail table.

### Step 9: Interactive Slicer Implementation

Implement dashboard filters for:

- CAFV Eligibility.
- Vehicle Type.
- Model.
- State.

### Step 10: Exploratory Data Analysis

Explore patterns across model years, manufacturers, models, vehicle categories, and geographical locations.

### Step 11: Insight Generation

Identify significant observations and separate verified findings from possible explanations.

### Step 12: Reporting

Present findings and potential business recommendations through interactive visualizations and analytical documentation.

---

# 8. Dashboard Workflow

The following workflow represents the high-level analytical process.

```mermaid
flowchart TD
    A[Raw EV Dataset] --> B[Data Understanding]
    B --> C[Data Cleaning]
    C --> D[Data Transformation]
    D --> E[Data Modelling]
    E --> F[KPI Development]
    F --> G[Interactive Tableau Dashboard]
    G --> H[Exploratory Analysis]
    H --> I[Business Insights]
    I --> J[Final Report]
```

### Workflow Visualization

**[INSERT WORKFLOW IMAGE HERE]**

`Workflow/workflow.png`

---

# 9. Key Analytical Findings & Business Insights

The following findings are based on the supplied dashboard observations.

## 9.1 Model-Year Outlier: 2023

**Observation:**

The overall model-year visualization displays approximately **37.1K vehicles for 2023**.

**Analytical Interpretation:**

The 2023 value represents a notable peak compared with other displayed model years.

**Business Implication:**

An unusual increase can influence trend analysis and future market assessments.

**Potential Recommendation:**

Investigate the underlying 2023 records, validate the model-year field, and compare the pattern against independent registration data before identifying its cause.

## 9.2 Geographical Analysis – Western United States

**Observation:**

The geographical dashboard highlights Washington in the western United States.

**Analytical Interpretation:**

The map allows stakeholders to examine the geographical concentration of EV registrations.

**Business Implication:**

Geographical distribution can help identify regions for additional market research and charging infrastructure assessments.

**Potential Recommendation:**

Compare Washington with other western states using consistent data coverage and appropriate geographical denominators.

## 9.3 Tesla Model Y Analysis

**Observation:**

Tesla Model Y appears prominently in the supplied model-level dashboard.

**Analytical Interpretation:**

The model has a significant visible presence in the selected registration data.

**Business Implication:**

Model-level analysis can help stakeholders understand vehicle representation and investigate manufacturer competitiveness.

**Potential Recommendation:**

Compare Tesla Model Y with other leading models across model years, states, vehicle categories, and CAFV eligibility.

## 9.4 CAFV Eligibility Analysis

**Observation:**

The dashboard divides vehicles into three categories:

- CAFV Eligible.
- CAFV Not Eligible.
- CAFV Unknown.

**Analytical Interpretation:**

The three categories provide a more transparent view of eligibility classifications.

**Business Implication:**

Eligibility segmentation supports policy-related analysis and helps identify records requiring additional validation.

**Potential Recommendation:**

Investigate unknown classifications and verify the underlying eligibility rules.

## 9.5 BEV vs PHEV Analysis

**Observation:**

The dashboard allows independent exploration of BEVs and PHEVs.

**Analytical Interpretation:**

Both technologies can be compared across manufacturers, models, states, and model years.

**Business Implication:**

The comparison helps stakeholders understand the composition of the EV population.

**Potential Recommendation:**

Use consistent denominators to compare BEV and PHEV distributions and examine differences across geographical segments.

## 9.6 State-Wise Vehicle Distribution

**Observation:**

The dashboard includes a geographical map displaying EV registrations by state.

**Analytical Interpretation:**

The visualization makes geographical differences easier to explore.

**Business Implication:**

State-level analysis can support regional market research and infrastructure planning.

**Potential Recommendation:**

Combine validated registration data with population, charging infrastructure, and market information for more complete geographical analysis.

## 9.7 Model-Wise Vehicle Distribution

**Observation:**

The dashboard provides a Top 10 vehicle model visualization with manufacturer and vehicle-type information.

**Analytical Interpretation:**

The model-level view allows a more detailed understanding of the vehicle population.

**Business Implication:**

Model-level analysis can support product benchmarking and market research.

**Potential Recommendation:**

Use model and state filters to investigate leading models and compare their geographical distribution.

---

# 10. Business Recommendations

| Stakeholder | Recommended Action |
|---|---|
| EV Manufacturers | Analyze manufacturer and model distribution to understand vehicle representation across geographical markets. |
| EV Dealers | Explore state-wise and model-wise patterns to support local inventory research. |
| Market Research Teams | Investigate model-year trends, BEV/PHEV distribution, and unusual observations. |
| Policymakers | Examine CAFV eligibility categories and investigate unknown classifications before evaluating program reach. |
| EV Infrastructure Planners | Use state-level distribution as an initial input for identifying areas requiring further charging infrastructure research. |

These recommendations should be validated using additional market, infrastructure, and registration information before operational decisions are made.

---

# 11. Final Analytical Report

## Executive Summary

The Electric Vehicle Market Analysis Dashboard provides an interactive overview of EV registrations through manufacturer, model, model-year, geographical, vehicle-type, and CAFV eligibility analysis.

The dashboard enables stakeholders to explore different market segments and identify patterns that may require further investigation.

## Major Observations

- Approximately 37.1K vehicles are displayed for model year 2023 in the overall view.
- Washington is visibly highlighted in the western United States geographical analysis.
- Tesla Model Y appears prominently in the model-level visualization.
- CAFV eligibility is separated into Eligible, Not Eligible, and Unknown.
- BEV and PHEV segments can be independently analyzed.
- State-wise and model-wise distributions provide additional market context.

## Market Trends

The model-year visualization highlights variations in recorded vehicle counts over time.

The 2023 peak is an important observation that should be validated before any causal explanation is proposed.

## CAFV Eligibility Findings

The dashboard distinguishes between known eligibility classifications and unknown records.

This separation helps stakeholders understand the distribution of eligibility status without incorrectly treating unknown records as known outcomes.

## BEV and PHEV Comparison

The dashboard supports independent exploration of fully electric and plug-in hybrid vehicle populations.

A detailed comparison can help stakeholders understand differences in manufacturer, model, model-year, and geographical representation.

## Geographical Findings

The geographical view provides a state-level overview and highlights Washington in the western United States.

Further analysis is necessary to validate geographical patterns and compare states using consistent denominators.

## Strategic Recommendations

1. Validate unusual model-year observations.
2. Investigate unknown CAFV classifications.
3. Compare BEV and PHEV distributions using consistent measures.
4. Explore geographical differences across states.
5. Investigate prominent models such as Tesla Model Y.
6. Combine registration data with additional market information for deeper analysis.

## Limitations and Further Investigation

- Registration counts do not necessarily represent total vehicle sales or active vehicles.
- The reason for the 2023 model-year peak is not established.
- Unknown CAFV records require further data-quality investigation.
- Geographical findings depend on the coverage and accuracy of the source data.
- Additional datasets are required to evaluate charging infrastructure, consumer demand, and policy effectiveness.

---

# 12. Project Learnings & Skills Demonstrated

This project demonstrates practical analytical and business intelligence capabilities.

| Skill | Application |
|---|---|
| Data Understanding | Understanding dataset structure and business context. |
| Data Cleaning | Reviewing data quality and inconsistent classifications. |
| Exploratory Data Analysis | Investigating patterns across multiple dimensions. |
| KPI Development | Designing measures for vehicle distribution and segment analysis. |
| Tableau | Developing interactive dashboards and visualizations. |
| Data Visualization | Presenting geographical, temporal, and categorical insights. |
| Business Intelligence | Translating analytical observations into business questions. |
| Analytical Storytelling | Communicating observations, interpretations, and recommendations. |
| Data-Driven Decision Making | Supporting further market investigation through interactive analysis. |

---

# 13. Repository Structure

The following is a suggested GitHub repository structure. Update it according to the actual files available in the project.

```text
EV-Market-Analysis/
│
├── README.md
│
├── Dataset/
│   └── [source-dataset-file]
│
├── Dashboard/
│   └── [tableau-workbook-file]
│
├── Screenshots/
│   ├── overall-dashboard.png
│   ├── cafv-eligible.png
│   ├── cafv-not-eligible.png
│   ├── cafv-unknown.png
│   ├── phev-analysis.png
│   └── bev-analysis.png
│
├── Workflow/
│   └── workflow.png
│
└── Reports/
    └── EV-analysis-report.pdf
```

Only include files that actually exist and are appropriate to share.

---

# 14. Conclusion

The **Electric Vehicle (EV) Market Analysis Dashboard** demonstrates how raw vehicle registration data can be transformed into meaningful business intelligence.

By combining KPI analysis, vehicle classification, CAFV eligibility, manufacturer performance, model-level analysis, model-year trends, and geographical visualization, the dashboard provides stakeholders with an interactive environment for exploring the EV market.

The project also demonstrates the importance of analytical discipline: identifying unusual patterns, validating data classifications, and separating observed facts from assumptions before making business recommendations.

Overall, this project highlights practical capabilities in data analysis, Tableau visualization, KPI development, exploratory data analysis, business intelligence, and analytical storytelling.

---

## Project Keywords

`Electric Vehicle Analysis` · `EV Market Analysis` · `Tableau Dashboard` · `Data Analytics` · `Business Intelligence` · `Exploratory Data Analysis` · `KPI Development` · `BEV` · `PHEV` · `CAFV Eligibility` · `Geographical Analysis` · `Data Visualization` · `Market Research`

---

**Author:** [vishnu pratap singh]

**Project:** Electric Vehicle (EV) Market Analysis Dashboard

**Visualization Tool:** Tableau

**GitHub Repository:** [https://github.com/vishnu-pratap-singh/EV_Vehicles_Data_Analysis-/edit/main/README.md]

.md]
