# deloitte-data-analytics-simulation
My completion of the Deloitte Data Analytics Job Simulation on Forage, including visuals, data tables, and certificate.
# Deloitte Data Analytics Job Simulation (Forage)

## Overview
Completed the Deloitte Australia Data Analytics virtual experience on Forage in January 2026. This project involved analyzing Daikibo telemetry data for machine downtime, creating visuals in Power BI and assessing equality metrics across factories and job roles.

Key skills demonstrated:
- Calculated measures (e.g., Downtime Minutes based on "unhealthy" status).
- Visualizations for insights (downtime by factory/device type).
- Equality analysis using Excel (scores classifying as Fair, Unfair, Highly Discriminative).

## Files Included
- **completion_certificate.pdf**: Official certificate of completion.
- **Task 5 Equality Table.xlsx**: Equality scores by factory and job role (e.g., Daikibo Shenzhen Sr. Manager: -21, Highly Discriminative). 
- **Daikibo's_Dashboard**: Power BI charts of downtime by Factory, downtime by Device Type and the combination of the two.
  
## Insights from the Project
- Highest downtime in factories like Daikibo Shenzhen and Seiko.
- Device types like LaserWelder and LaserCutter show significant unhealthy periods.
- Equality analysis revealed biases, e.g., highly discriminative scores for senior roles in some factories.

## How I Built This
- Imported JSON telemetry data into Power BI.
- Flattened nested fields (location.factory, data.status) using Power Query.
- Created DAX measure: `Downtime Minutes = SUMX('daikibo-telemetry-data', IF([Status] = "unhealthy", 10, 0))`.
- Generated bar charts for analysis.
  
Completed as part of my studies at ZCAS University, Lusaka.
