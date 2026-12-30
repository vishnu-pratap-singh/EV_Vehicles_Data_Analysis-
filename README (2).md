# Electric Vehicle (EV) Market Analysis Dashboard

> **Turning electric-vehicle registration data into decision-ready market intelligence.**  
> An interactive Tableau dashboard for exploring EV adoption, vehicle technology mix, CAFV eligibility, manufacturer and model distribution, model-year patterns, and state-level concentration.

![Tableau](https://img.shields.io/badge/Visualization-Tableau-E97627?logo=tableau&logoColor=white)
![Analytics](https://img.shields.io/badge/Focus-Exploratory%20Data%20Analysis-2F6B8A)
![Domain](https://img.shields.io/badge/Domain-Electric%20Vehicles-2E8B57)
![Documentation](https://img.shields.io/badge/Documentation-GitHub-181717?logo=github)

---

## Project Overview

The **Electric Vehicle (EV) Market Analysis Dashboard** examines vehicle registration data to help users understand where EVs are concentrated, which manufacturers and models appear most frequently, how the market is split between Battery Electric Vehicles (BEVs) and Plug-in Hybrid Electric Vehicles (PHEVs), and how vehicles are classified under Clean Alternative Fuel Vehicle (CAFV) eligibility.

The business problem is not simply counting registrations. Stakeholders need to compare segments consistently, identify patterns across model years and locations, and distinguish known eligibility outcomes from records whose eligibility is unknown. The dashboard brings these perspectives into one interactive Tableau experience.

Users can filter the analysis by **CAFV eligibility (Eligible, Not Eligible, Unknown), vehicle type (BEV/PHEV), model, and state**. These views can support market monitoring, portfolio assessment, geographic exploration, and the prioritization of further investigation. The dashboard describes registration patterns in the supplied dataset; it should not, by itself, be interpreted as a measure of total market share, sales, or causal impact.

## Business Problem

EV market data can be difficult to interpret when vehicle types, manufacturers, model years, eligibility classifications, and locations are examined separately. The analysis addresses the following questions:

- How are registrations distributed across model years?
- How does the observed mix of BEVs and PHEVs compare?
- How are vehicles distributed across CAFV eligibility categories?
- Which manufacturers and models appear most frequently in the selected data?
- Which states and geographic areas show higher concentrations?
- Are there unusual observations that warrant validation or deeper investigation?

An interactive dashboard makes these questions easier to explore because users can change filters and examine how the KPIs and visualizations respond, rather than relying on a single static summary.

## Project Story — STAR Method

### Situation

Electric-vehicle adoption is an evolving market topic for manufacturers, dealers, policymakers, infrastructure planners, and market researchers. Registration data contains multiple dimensions, and a consolidated view is useful for understanding the composition and distribution of the vehicles represented in the dataset.

### Task

The objective was to develop an interactive analytical view that makes the dataset easier to explore and supports comparisons across:

- BEV and PHEV vehicle types.
- CAFV Eligible, Not Eligible, and Unknown categories.
- Model years, manufacturers, and individual models.
- State-level and broader geographic distribution.

### Action

The project is presented through a Tableau dashboard with KPI summaries, a model-year trend view, a state map, manufacturer rankings, a CAFV eligibility breakdown, and a model-level detail table. Interactive filters allow users to isolate segments and compare the resulting distributions.

The analytical workflow is documented below. Specific cleaning rules, calculated-field definitions, and data-model details should be added to this README once they are confirmed against the workbook and source dataset; they are not assumed here.

### Result

The dashboard provides a single place to explore EV registration patterns and inspect segment-level differences. The supplied dashboard views highlight a model-year peak in 2023, a visible geographic concentration in the western United States, Tesla Model Y among the prominent models shown, and distinct CAFV and BEV/PHEV segments. These are descriptive observations from the displayed views, not evidence of the causes behind those patterns.

---

## Dashboard Preview & Analysis

Replace each placeholder with the corresponding screenshot committed to the `Screenshots/` directory. The filenames below follow the suggested repository structure.

### 1. Overall EV Market Analysis

![Overall EV Market Dashboard](Screenshots/overall-dashboard.png)

**What the dashboard displays:** An overview of the registration dataset, including headline KPIs, vehicles by model year, state-level distribution, leading manufacturers, CAFV eligibility composition, and leading vehicle models.

**Analytical question:** What does the overall EV population in the dataset look like, and how is it distributed across time, geography, manufacturers, models, and eligibility categories?

**What stakeholders can learn:** The overview provides a baseline for understanding the dataset before applying segment filters. It also helps users identify areas that may require a more detailed drill-down.

**Business insight:** The dashboard makes it possible to compare the overall vehicle mix with the filtered views below. The model-year chart shows an observed peak of approximately **37.1K vehicles in 2023** in the supplied overall view. This is an observation to investigate, not an explanation of why registrations increased.

### 2. CAFV Eligible Vehicle Analysis

![CAFV Eligible Vehicle Analysis](Screenshots/cafv-eligible.png)

**What the dashboard displays:** The dashboard filtered to vehicles classified as CAFV Eligible, with the same KPI, model-year, state, manufacturer, and model views available for exploration.

**Analytical question:** What characteristics and distribution patterns are visible among vehicles classified as CAFV Eligible?

**What stakeholders can learn:** Users can inspect which manufacturers and models appear in this segment, how the model-year profile changes, and where eligible vehicles are represented geographically.

**Business insight:** Eligibility segmentation can help analysts and policy stakeholders examine the composition of the eligible vehicle population. The dashboard does not establish why a vehicle qualifies; eligibility rules and source-field definitions should be checked before drawing policy conclusions.

### 3. CAFV Not Eligible Vehicle Analysis

![CAFV Not Eligible Vehicle Analysis](Screenshots/cafv-not-eligible.png)

**What the dashboard displays:** The dashboard filtered to the CAFV Not Eligible category, retaining the model-year, state, manufacturer, and model breakdowns.

**Analytical question:** Which vehicle types, models, manufacturers, model years, and locations are represented in the not-eligible segment?

**What stakeholders can learn:** The filtered view allows comparison with eligible vehicles and helps identify whether the segment has a different vehicle or geographic composition.

**Business insight:** Manufacturers, dealers, and policy analysts can use this view to identify segments for further review. A not-eligible classification should not automatically be interpreted as poor vehicle performance or lack of consumer demand.

### 4. CAFV Unknown Vehicle Analysis

![CAFV Unknown Vehicle Analysis](Screenshots/cafv-unknown.png)

**What the dashboard displays:** The dashboard filtered to vehicles whose CAFV eligibility is recorded as Unknown.

**Analytical question:** How large and how varied is the group for which eligibility is not established in the available data?

**What stakeholders can learn:** Users can inspect the manufacturers, models, model years, and locations associated with unknown eligibility records.

**Business insight:** Unknown values are analytically important because they are not equivalent to either Eligible or Not Eligible. A sizeable unknown segment can affect comparisons and should be considered when interpreting eligibility proportions. Further work should establish whether unknown status results from missing attributes, unavailable source information, or a classification process.

### 5. PHEV Analysis

![PHEV Analysis](Screenshots/phev-analysis.png)

**What the dashboard displays:** The dashboard filtered to Plug-in Hybrid Electric Vehicles (PHEVs), showing their model-year distribution, state distribution, manufacturer mix, model mix, and CAFV classification.

**Analytical question:** How are PHEVs represented across manufacturers, models, model years, locations, and CAFV categories?

**What stakeholders can learn:** The view supports a focused review of plug-in hybrid registrations and provides a basis for comparison with the BEV segment.

**Business insight:** PHEV analysis can help stakeholders understand the role of plug-in hybrids in the observed vehicle population. Comparisons should use the same filters and clearly defined denominators so that differences are not caused by inconsistent selections.

### 6. BEV Analysis

![BEV Analysis](Screenshots/bev-analysis.png)

**What the dashboard displays:** The dashboard filtered to Battery Electric Vehicles (BEVs), with model-year, state, manufacturer, model, and CAFV eligibility views.

**Analytical question:** Which BEV manufacturers and models are most represented in the dataset, and how does their distribution vary by year and state?

**What stakeholders can learn:** Users can explore the BEV segment independently and compare its profile with the PHEV view.

**Business insight:** BEV analysis can inform questions about fully electric vehicle adoption and the distribution of BEV models. It can also help identify locations and vehicle models for further market or infrastructure research.

---

## Key Performance Indicators (KPIs)

The dashboard uses summary measures and distribution views to make the dataset easier to interpret. KPI values are intentionally not repeated here because the values change with the selected filters.

| KPI | Business meaning | Why it matters |
|---|---|---|
| **Total Electric Vehicles** | Count of EV records in the current selection. | Establishes the size of the population being analyzed and provides context for other measures. |
| **Total BEV Vehicles** | Count of records classified as Battery Electric Vehicles. | Measures the BEV segment within the selected dataset and supports comparison with PHEVs. |
| **Total PHEV Vehicles** | Count of records classified as Plug-in Hybrid Electric Vehicles. | Measures the PHEV segment and supports vehicle-technology comparisons. |
| **CAFV Eligible Vehicles** | Count of records classified as CAFV Eligible. | Shows the size of the eligible segment under the source data's classification. |
| **CAFV Not Eligible Vehicles** | Count of records classified as CAFV Not Eligible. | Makes the not-eligible segment visible for comparison and further investigation. |
| **CAFV Unknown Vehicles** | Count of records whose CAFV status is Unknown. | Exposes classification uncertainty rather than combining unknown records with known outcomes. |
| **EV Distribution by State** | Count of EV records associated with each state. | Helps identify geographic concentrations and supports regional comparisons. |
| **Top Vehicle Manufacturers** | Manufacturer-level vehicle counts, typically displayed as a ranked view. | Helps identify the manufacturers most represented in the selected data. |
| **Top Vehicle Models** | Model-level vehicle counts, with related make and vehicle-type details. | Highlights prominent models and supports product-level analysis. |
| **EV Distribution by Model Year** | Count of EV records by model year. | Shows the shape of the observed model-year distribution and helps flag unusual peaks or drops. |
| **Average Electric Range** | Average electric-range value for the current selection, where available in the source data. | Provides a range-related characteristic for comparing selected segments. |

**Interpretation note:** Counts and percentages depend on the active slicers and the measure denominator. A filtered result should always be interpreted in the context of the selected CAFV category, vehicle type, model, and state.

## Tools & Technologies

| Tool / Technology | Role in the project | Usage status |
|---|---|---|
| **Tableau** | Interactive dashboard development, visual analytics, maps, KPI presentation, and filters. | Confirmed by the supplied dashboard screenshots. |
| **GitHub** | Project version control and portfolio documentation. | Intended repository/presentation platform. |

Excel, Power BI, DAX, and other tools are not listed as project technologies because their use has not been confirmed. The supplied dashboard is identified as Tableau, so this README does not describe it as a Power BI or DAX project.

## Analytical Methodology

The following is the end-to-end analytical framework for this project. Implementation-specific details should be documented after checking the source data and Tableau workbook.

1. **Data understanding** — Review the dataset's purpose, grain, available fields, and intended analytical questions.
2. **Data inspection** — Examine field types, category values, date/model-year coverage, duplicate candidates, and missing-value patterns.
3. **Data cleaning** — Validate records and standardize inconsistent values where required. The exact transformations should be recorded from the implemented workflow.
4. **Data transformation** — Prepare fields and categories needed for vehicle-type, CAFV, model-year, manufacturer, model, and state analysis.
5. **Missing and unknown values** — Preserve the distinction between Unknown and known eligibility categories; investigate missing or unclassified values rather than silently assigning a status.
6. **KPI creation** — Define vehicle counts, segment counts, average electric range, and percentage measures with explicit aggregation and denominator rules.
7. **Data modelling** — Confirm the dataset grain, field relationships, and aggregation behavior used by the workbook. No separate multi-table model is assumed in this documentation.
8. **Dashboard development** — Organize KPI summaries, trend analysis, geographic distribution, manufacturer rankings, eligibility composition, and model-level detail into a navigable view.
9. **Interactive slicers** — Enable filtering by CAFV eligibility, vehicle type, model, and state.
10. **Exploratory data analysis** — Compare segments, review year patterns, inspect geographic concentration, and identify unusual marks.
11. **Insight generation** — Separate direct observations from possible explanations and identify questions requiring validation.
12. **Reporting and recommendations** — Translate the findings into practical areas for further investigation by market and policy stakeholders.

## Dashboard Workflow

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

![EV Analysis Workflow](Workflow/workflow.png)

> The workflow is a high-level representation of the analytical process. The KPI development step is tool-neutral; DAX is not claimed because the supplied dashboard is a Tableau dashboard.

## Key Analytical Findings & Business Insights

The findings below are based on the supplied dashboard screenshots and observations. **Observation** describes what is visible; **interpretation** explains what it may indicate; **business implication** and **recommendation** identify potential next steps. Interpretations are not causal conclusions.

### 1. Model-year peak in 2023

- **Observation:** The overall model-year chart shows approximately **37.1K vehicles for 2023**, visibly higher than adjacent years in that view.
- **Analytical interpretation:** The 2023 value is an unusual peak in the displayed time distribution and warrants validation against the underlying records.
- **Business implication:** A pronounced peak can affect trend interpretation, forecasting inputs, and comparisons between model years.
- **Potential recommendation:** Validate the 2023 records, confirm the model-year field and aggregation logic, and compare the pattern with an independent registration source before attributing a cause.

### 2. Western United States geographic view

- **Observation:** The dashboard includes a US state map, and the supplied overall view visibly emphasizes Washington in the western United States.
- **Analytical interpretation:** The map provides a way to inspect geographic concentration, but the displayed pattern should be checked for data coverage, state assignment, and map-label aggregation before being generalized to the entire western region.
- **Business implication:** Geographic concentration analysis can help identify where market research, dealer coverage, and charging-infrastructure assessments may be relevant.
- **Potential recommendation:** Validate state-level counts and compare Washington with other western states using consistent filters and denominators. Avoid treating a single state or map label as representative of the whole region.

### 3. Tesla Model Y

- **Observation:** Tesla Model Y appears prominently in the supplied model-level view and is one of the leading models shown.
- **Analytical interpretation:** The model has a meaningful presence within the selected records represented by that view.
- **Business implication:** Model-level visibility can help manufacturers, dealers, and analysts understand which products are prominent in the dataset.
- **Potential recommendation:** Compare Model Y with other leading models across model year, state, vehicle type, and CAFV eligibility to understand where its observed presence is concentrated.

### 4. CAFV eligibility segmentation

- **Observation:** The dashboard separates vehicles into **Eligible**, **Not Eligible**, and **Unknown** categories.
- **Analytical interpretation:** The three-way segmentation distinguishes known classifications from records whose eligibility is not established in the available data.
- **Business implication:** Treating Unknown as a separate category improves transparency and prevents the eligibility picture from being overstated.
- **Potential recommendation:** Review the source attributes and classification rules behind Unknown records, and document the denominator used for every eligibility percentage.

### 5. BEV versus PHEV comparison

- **Observation:** The dashboard provides separate BEV and PHEV filters and corresponding segment views.
- **Analytical interpretation:** The two vehicle technologies can be compared across manufacturer, model, model year, state, and CAFV classification.
- **Business implication:** A segment comparison can support product planning and market research, provided the same selection logic is used for both categories.
- **Potential recommendation:** Compare BEV and PHEV counts and shares using a consistent total-population denominator, then investigate differences by state and model rather than relying on a single overall figure.

### 6. State-wise market distribution

- **Observation:** A state map visualizes the geographic distribution of vehicle records.
- **Analytical interpretation:** The map helps identify locations that may have higher or lower recorded counts in the selected dataset.
- **Business implication:** Geographic patterns can guide further research into regional demand, dealer presence, and infrastructure planning.
- **Potential recommendation:** Validate geographic coverage and compare state-level counts with population, registration coverage, or other suitable denominators before making market-size comparisons.

### 7. Model-wise market distribution

- **Observation:** A model-level table presents vehicle models alongside make, vehicle type, and count/share information; Tesla Model Y is prominent in the supplied view.
- **Analytical interpretation:** The table enables a more granular view of the vehicle mix than manufacturer-level totals alone.
- **Business implication:** Model-level analysis can reveal which products are represented in the selected records and where segment-level differences may exist.
- **Potential recommendation:** Use the Top N control and filters to compare leading models across states, model years, and CAFV categories. Confirm that ranking and percentage calculations respond correctly to filter changes.

## Business Recommendations

The dashboard supports the following evidence-led areas for further action. These are recommendations for investigation and planning, not claims that specific commercial outcomes have already been achieved.

| Stakeholder | Recommended use of the analysis |
|---|---|
| **EV manufacturers** | Review manufacturer and model distributions by state and model year. Use segment filters to understand where their models are represented and identify markets for deeper customer and competitor research. |
| **EV dealers** | Explore state-level and model-level patterns to inform local inventory questions. Validate dashboard findings against current local sales and inventory information before making purchasing decisions. |
| **Market research teams** | Use the BEV/PHEV and CAFV filters to define comparable segments. Investigate the 2023 model-year peak and prominent model observations with source-level validation. |
| **Policymakers** | Examine CAFV Eligible, Not Eligible, and Unknown categories separately. Review eligibility definitions and data completeness before using the results to assess program reach or policy effectiveness. |
| **EV infrastructure planners** | Use the state map as an initial screening view for geographic research. Combine validated registration counts with charging utilization, population, travel, and grid-capacity data before prioritizing infrastructure investment. |

## Final Analytical Report

### Executive summary

The Tableau dashboard provides an interactive view of EV registrations across vehicle type, CAFV eligibility, model year, manufacturer, model, and state. Its purpose is to make the composition and distribution of the supplied dataset easier to understand and to support focused exploration by business and policy stakeholders.

### Major observations

- The overall model-year view shows an observed peak of approximately **37.1K vehicles in 2023**.
- The state map highlights Washington in the western United States in the supplied overall view.
- Tesla Model Y appears prominently in the model-level analysis.
- CAFV eligibility is separated into Eligible, Not Eligible, and Unknown categories.
- BEV and PHEV filters allow the two vehicle technologies to be explored independently.
- State and model views provide geographic and product-level detail.

### Market trends

The model-year chart makes changes in the recorded vehicle population visible over time. The 2023 peak is an important point for follow-up, but the chart alone does not establish whether the pattern reflects market growth, data coverage, reporting changes, or another factor.

### CAFV eligibility findings

The dashboard's three-category structure is useful because Unknown records remain distinct from known eligible and not-eligible records. The eligibility distribution should be interpreted alongside source-field completeness and the rules used to assign each category.

### BEV and PHEV comparison

The dashboard supports a direct comparison of BEV and PHEV populations and their manufacturer, model, year, state, and CAFV profiles. A reliable comparison requires consistent filters, aggregation rules, and percentage denominators.

### Geographical findings

The state map provides a geographic overview and visibly emphasizes Washington in the supplied overall view. State-level counts should be validated for completeness and compared using appropriate denominators before being treated as relative market penetration.

### Strategic recommendations

1. Validate the 2023 model-year peak against the underlying records and an independent source.
2. Review Unknown CAFV records and document the eligibility classification logic.
3. Compare BEV and PHEV segments using consistent denominators and filters.
4. Investigate the state-level pattern, particularly the visible western US concentration, after validating geographic assignments.
5. Use model-level analysis to examine Tesla Model Y and other prominent models across states and years.

### Limitations and further investigation

- The dashboard is based on the supplied registration dataset and may not represent the entire EV market.
- Registration counts should not automatically be interpreted as sales, active vehicles, market share, or consumer demand.
- The reason for the 2023 peak is not established by the visualization.
- Unknown CAFV status requires source-level investigation.
- State-level patterns should be checked for completeness, geographic coding, and aggregation behavior.
- The analysis does not establish causal relationships or measure policy effectiveness.
- The data's refresh date, coverage period, source provenance, and detailed cleaning rules should be documented when confirmed.

## Project Learnings & Skills Demonstrated

This project demonstrates the ability to structure a business question, explore a multi-dimensional dataset, and communicate findings through an interactive BI dashboard.

| Skill area | Demonstrated capability |
|---|---|
| **Data understanding and quality awareness** | Considering data grain, category definitions, missing values, and unknown classifications. |
| **Exploratory Data Analysis (EDA)** | Exploring distributions by year, state, manufacturer, model, vehicle type, and eligibility. |
| **KPI development** | Defining measures that summarize the selected population and support segment comparisons. |
| **Tableau dashboard design** | Presenting KPI summaries, trend charts, geographic views, rankings, detail tables, and interactive filters. |
| **Data visualization** | Selecting visual forms suited to time trends, geographic distribution, category composition, and ranked comparisons. |
| **Business intelligence** | Translating dashboard outputs into questions and potential actions for different stakeholders. |
| **Analytical storytelling** | Separating observed facts from interpretation, recommendations, and areas requiring validation. |

> **Tool accuracy:** Tableau is the confirmed visualization platform in the supplied screenshots. Power BI and DAX are not claimed as tools used in this project.

## Suggested Repository Structure

The following is a suggested structure. Adjust folder names and file paths to match the actual contents of your GitHub repository.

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

Do not add empty or placeholder files to the repository merely to match this example. Include only files that are actually available and appropriate to share.

## Conclusion

The **Electric Vehicle (EV) Market Analysis Dashboard** demonstrates how registration data can be organized into a practical business intelligence experience. By bringing together vehicle-type comparisons, CAFV eligibility, model-year trends, manufacturer and model rankings, and state-level distribution, the dashboard enables stakeholders to move from a high-level overview to focused segment analysis.

The project also demonstrates an important analytical discipline: unusual patterns—such as the 2023 model-year peak—should be identified, validated, and investigated before their causes are inferred. This combination of interactive visualization, KPI thinking, data-quality awareness, and evidence-led storytelling is directly relevant to Data Analyst, Business Analyst, and BI Analyst roles.

---

## Project Keywords

`Electric Vehicle Analysis` · `EV Market Analysis` · `Tableau Dashboard` · `Business Intelligence` · `Data Analytics` · `Exploratory Data Analysis` · `KPI Development` · `BEV` · `PHEV` · `CAFV Eligibility` · `Geospatial Analysis` · `Data Visualization` · `Market Trends`

---

**Author:** [Your Name]  
**Project:** Electric Vehicle (EV) Market Analysis Dashboard  
**Visualization Tool:** Tableau  
**Repository:** [Add GitHub repository URL]
