# ⚡ Electric Vehicle (EV) Market Analysis Dashboard

> **Transforming Electric Vehicle Registration Data into Actionable Business Intelligence.**

An interactive Tableau dashboard designed to analyze EV market distribution, vehicle adoption patterns, CAFV eligibility, manufacturer performance, model popularity, and geographical trends.

![Tableau](https://img.shields.io/badge/Visualization-Tableau-E97627?logo=tableau&logoColor=white)
![Data Analytics](https://img.shields.io/badge/Domain-Data%20Analytics-blue)
![Business Intelligence](https://img.shields.io/badge/Focus-Business%20Intelligence-green)
![GitHub](https://img.shields.io/badge/Platform-GitHub-black?logo=github)

---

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

**Technology clarification:** Tableau is confirmed by the supplied dashboard screenshots. Power BI, D
