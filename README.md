# Global HIV Trends and Treatment Effectiveness Analysis

## Project Overview

An interactive healthcare analytics project developed in Microsoft Power BI to explore global HIV trends, regional disparities, antiretroviral therapy (ART) coverage and mortality outcomes between 2000 and 2024.

The project was completed as part of the 10Alytics Health Tech Data Analytics programme and subsequently refined to improve analytical accuracy, data interpretation, report functionality and visual presentation.

Drawing on my professional background in healthcare, the project explores how population health data can support informed decision making, performance monitoring and resource prioritisation.

## Tools and Technologies

* Microsoft Power BI Desktop
* Microsoft Excel
* Power Query
* DAX (Data Analysis Expressions)
* Relational data modelling
* Interactive data visualisation

## Business Objectives

The analysis was designed to:

* Examine historical trends in HIV infections and HIV-related deaths.
* Assess the distribution of people living with HIV across WHO regions.
* Evaluate changes in antiretroviral treatment coverage over time.
* Identify countries with the highest burden of new infections and HIV-related deaths.
* Explore the relationship between treatment coverage and mortality outcomes.
* Identify regional disparities and opportunities for further investigation.
* Support healthcare planning and resource allocation through the use of data.

## Dashboard Preview

### Page 1: Global Overview

![Global Overview](01_Global_Overview.png)

Provides an overview of the global HIV burden, historical trends and regional differences in treatment coverage.

Key features:

* People living with HIV, HIV-related deaths and new infection KPIs.
* Historical infection and mortality trends.
* Average ART coverage over time.
* Regional comparisons of treatment coverage and HIV prevalence counts.
* Interactive year, region and country filters.

### Page 2: Treatment and Mortality Analysis

![Treatment and Mortality Analysis](02_Treatment_and_Mortality_Analysis.png)

Provides a more detailed examination of treatment coverage, infection burden and mortality outcomes at country level.

Key features:

* Average ART coverage.
* Year on year percentage change in HIV-related deaths.
* Annual deaths-to-prevalence ratio.
* Top five countries by new HIV infections.
* Top five countries by annual HIV-related deaths.
* Scatter plots exploring relationships between treatment coverage, infections and mortality outcomes.

## Data Preparation and Modelling

The source dataset was structured into a relational star schema to support efficient filtering, aggregation and analysis.

The data model comprises:

* HIV fact table containing indicator values and associated identifiers.
* Country dimension table.
* Year dimension table.
* Indicator dimension table.
* Dedicated measures table for organising DAX calculations.

Data preparation and validation included:

* Reviewing data structure and indicator definitions.
* Establishing relationships between fact and dimension tables.
* Reviewing missing values and unusual observations.
* Investigating anomalous results at country level.
* Validating calculations against underlying records.
* Testing filter interactions across report pages.

## DAX and Analytical Techniques

DAX measures were developed to calculate and present:

* People living with HIV.
* Total HIV-related deaths.
* New HIV infections.
* Average ART coverage.
* Annual deaths-to-prevalence ratio.
* Year on year percentage change in HIV-related deaths.
* Dynamic KPI reporting years.

Additional analytical and reporting techniques included:

* Filter context management.
* Comparisons with the previous year.
* Conditional calculations.
* Dynamic Top N filtering.
* Logarithmic scaling for highly variable infection counts across countries.
* Bubble charts incorporating population burden.
* Synchronised slicers and the use of bookmarks to reset filters.

Historical trend charts retain the full available time series, while KPIs and comparative visuals respond to the selected year.

## Key Findings

### 2024 Global Snapshot

| Indicator | Value |
| --- | ---: |
| People living with HIV | Approximately 35 million |
| HIV-related deaths | 523,000 |
| New HIV infections | 984,000 |
| Average country ART coverage | 66.4% |
| Annual deaths-to-prevalence ratio | 1.49% |
| HIV-related deaths YoY change | +1.17% |

All figures are derived from the supplied project dataset.

### 1. Reductions in infections and deaths over time

New HIV infections declined substantially between 2000 and 2024. HIV-related deaths initially increased, peaking around 2004, before following a sustained downward trend.

However, the latest year on year increase in deaths highlights the importance of continued monitoring despite favourable trends over the study period.

### 2. Increased access to antiretroviral treatment

Average country ART coverage increased substantially over the study period.

Between 2020 and 2024, average coverage increased from 59.2% to 66.4%, representing an improvement of 7.2 percentage points.

### 3. Geographical disparities remain

Africa accounted for approximately 26.3 million people living with HIV in 2024, representing around 75% of the total recorded in the dataset.

Despite carrying the greatest HIV burden, Africa also recorded the highest average country ART coverage among the six WHO regions in 2024.

| WHO Region | Average ART Coverage |
| --- | ---: |
| Africa | 76.8% |
| Europe | 69.0% |
| South-East Asia | 67.0% |
| Americas | 66.5% |
| Eastern Mediterranean | 51.8% |
| Western Pacific | 48.0% |

These differences highlight the importance of considering both disease burden and treatment access when assessing regional healthcare needs.

### 4. Countries with a high HIV burden remain a priority

South Africa recorded the highest number of new HIV infections in 2024, at approximately 170,000, despite reporting ART coverage of 81%.

South Africa, Mozambique and Nigeria also recorded the highest numbers of HIV-related deaths.

This demonstrates why treatment coverage should be considered alongside population burden, prevention, testing and other healthcare outcomes.

### 5. Treatment coverage and mortality outcomes

The scatter plot comparing ART coverage and the annual deaths-to-prevalence ratio suggests an inverse association between the two indicators.

Countries with higher treatment coverage generally demonstrate lower deaths-to-prevalence ratios, although considerable variation remains.

This is an observed association rather than evidence of causation. Additional clinical, demographic and socioeconomic information would be required to investigate the relationship further.

## Healthcare Recommendations

Based on the findings, potential areas for further investigation and healthcare planning include:

* Prioritising countries with a high HIV burden and comparatively low treatment coverage.
* Strengthening access to HIV testing, treatment initiation and retention in care.
* Investigating persistent mortality in countries with relatively high treatment coverage.
* Monitoring regional inequalities in treatment access.
* Maintaining prevention initiatives alongside treatment expansion.
* Improving demographic and socioeconomic data collection to support more targeted interventions.
* Monitoring performance over time to identify emerging changes in infections and mortality.

## Data Quality and Analytical Limitations

Several limitations were identified during the analysis and subsequent refinement of the report.

### Missing and anomalous data

Some indicators contain missing observations for particular countries and years. Aggregated results therefore reflect the available records and may not represent complete global totals.

Unusual values at country level were investigated against the underlying dataset rather than automatically removed.

### Small population effects

Countries with very small recorded HIV populations can produce disproportionately high deaths-to-prevalence ratios.

To reduce the influence of these observations, the scatter plot comparing ART coverage and the deaths-to-prevalence ratio includes only countries with at least 1,000 people living with HIV.

This threshold is specific to that visual and is not applied to the wider dashboard.

### Interpretation of mortality

The annual deaths-to-prevalence ratio is calculated as:

Annual HIV-related deaths / People living with HIV

This is a descriptive indicator at population level and should not be interpreted as an individual mortality probability or survival rate.

### Treatment coverage aggregation

Regional and global ART coverage figures represent averages of available country coverage values rather than estimates weighted by population.

### Correlation and causation

The dataset supports descriptive and exploratory analysis but does not establish causal relationships between treatment coverage and mortality outcomes.

### Additional data requirements

Further analysis would benefit from:

* Age and gender breakdowns.
* Socioeconomic information.
* HIV testing and diagnosis rates.
* Treatment adherence and retention data.
* Viral suppression rates.
* Healthcare access indicators.
* More detailed information on data completeness and estimation methods.

## Repository Contents

| File | Description |
| --- | --- |
| [Global_HIV_Analysis.pbix](Global_HIV_Analysis.pbix) | Interactive Power BI report |
| [Global_HIV_Dashboard.pdf](Global_HIV_Dashboard.pdf) | PDF version of the dashboard |
| [HIV_dataset.xlsx](HIV_dataset.xlsx) | Source project dataset |
| [01_Global_Overview.png](01_Global_Overview.png) | Global overview dashboard preview |
| [02_Treatment_and_Mortality_Analysis.png](02_Treatment_and_Mortality_Analysis.png) | Treatment and mortality dashboard preview |

## How to Use the Report

1. Download the Power BI (.pbix) file.
2. Open the file in Microsoft Power BI Desktop.
3. Explore the two report pages.
4. Use the year, region and country slicers to investigate different populations.
5. Hover over visualisations to explore individual data points.
6. Use the Reset Filters button to restore the default report view.

The PDF version provides a static alternative for users without Power BI Desktop.

If refreshing the report data, the Excel source file path may need to be updated to reflect its location on your computer.

## Skills Demonstrated

* Healthcare data analysis
* Data preparation and validation
* Relational data modelling
* DAX measure development
* KPI design and performance reporting
* Trend analysis
* Exploratory data analysis
* Data quality investigation
* Critical interpretation of healthcare indicators
* Interactive dashboard development
* Data storytelling and communication
* Translating analytical findings into healthcare recommendations

## Data Source and Acknowledgements

The dataset and original project brief were provided as part of the 10Alytics Health Tech Data Analytics programme.

The report was subsequently refined to improve its analytical methodology, usability, interpretation and presentation as a professional portfolio project.

The findings are intended for educational and portfolio purposes and should not be treated as independently validated official global HIV statistics.

## Author

**Marc Riley**

Senior NHS Healthcare Professional | Healthcare Data Analytics | Business Intelligence | Service Improvement

This project forms part of my professional development portfolio, combining my healthcare experience with data analytics, business intelligence and service improvement.
