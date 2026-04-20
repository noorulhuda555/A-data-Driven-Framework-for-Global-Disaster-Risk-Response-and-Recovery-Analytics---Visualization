# Resilience Under Pressure: A Data-Driven Framework for Global Disaster Risk, Response, and Recovery Analytics

## Project Overview
This project presents a comprehensive data-driven framework for analyzing global disaster resilience.It develops three core mathematical indices—**Disaster Impact Index (DII)**, **Resilience Recovery Score (RRS)**, 
and **Composite Resilience Index (CRI)**  to help the Global Disaster Humanitarian Response Agency (GDHRA) optimize resource allocation and intervention strategiesThe research highlights that **adaptive capacity** 
(governance, infrastructure, and wealth) is the primary determinant of resilience

---

## Key Features
**Multi-Source Integration**: Combines socio-economic indicators from the World Bank (WDI) with disaster fatality and economic loss data from Our World in Data
**Rigorous Methodology**: Features a systematic preprocessing pipeline including data reshaping, linear interpolation for missing values, and outlier removal
**Advanced Analytics**: Implements feature engineering for 15 key variables representing exposure, vulnerability, and adaptive capacity
**Interactive Visualization**: Includes four Tableau dashboards for temporal, geographical, and driver-based analysis

---

## Technical Stack
**Programming Language**: Python 3.9
**Libraries**: Pandas, NumPy, Scikit-learn
**Visualization**: Tableau Desktop Public
**Data Processing**: Excel for initial cleaning and Python for automated pipelines

## Dashboard Insights
The analysis is presented through four main dashboard views:

### Dashboard 1: Global Resilience Landscape
Visualizes the "Global Resilience Divide" through a choropleth world map and resilient nations ranking\
<img width="1919" height="1079" alt="Screenshot 2026-04-20 050415" src="https://github.com/user-attachments/assets/6410db0b-9d2e-409a-a3ad-26729c4a0964" />


### Dashboard 2: Temporal Analysis
Tracks the evolution of resilience from 2005 to 2024, highlighting a sharp decline in global resilience post-2020 due to escalating climate risks
<img width="1919" height="1079" alt="Screenshot 2026-04-20 050741" src="https://github.com/user-attachments/assets/51819e7a-be97-4552-82c9-e3e6216c9d85" />


### Dashboard 3: Drivers of Resilience
Identifies which factors (e.g., healthcare, governance, or economic safety nets) yield the highest resilience returns
<img width="1919" height="1079" alt="Screenshot 2026-04-20 050643" src="https://github.com/user-attachments/assets/3090545d-6904-4f23-8fcd-c225ca3ee8a1" />


### Dashboard 4: Recovery Dynamics
Explores the relationship between wealth and governance in disaster recovery speed
<img width="1919" height="1079" alt="Screenshot 2026-04-20 050705" src="https://github.com/user-attachments/assets/e00eb2b1-fca3-49e7-a67d-13443a35a285" />

---
### data sources:

https://databank.worldbank.org/source/world-development-indicators

https://ourworldindata.org/grapher/deaths-from-natural-disasters?tab=table&overlay=download-data

https://ourworldindata.org/grapher/direct-economic-loss-attributed-to-disasters

--- 

## Results
**Resilience Divide**: Developed nations show 3–5 times higher CRI scores than developing countries
**The Governance Mediator**: While wealth helps, strong governance is a critical mediator for fast recovery
**Threshold Effect**: Extremely high economic losses correlate with near-zero recovery rates, suggesting a "tipping point" where damage overwhelms all capacity

---
