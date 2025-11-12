# Energy-Consumption-BI

## Project Description
This **Business Intelligence (BI)** project aims to **analyze and visualize renewable energy consumption** in the United States from **1973 to 2024**.

Using **Tableau**, we built a decision-making model and interactive dashboards to track the evolution of different energy sources (solar, wind, biomass, etc.) and identify key trends in renewable energy consumption.

---

## Dataset
**Source:** [U.S. Monthly Renewable Energy Consumption by Source and Sector (Kaggle)](https://www.kaggle.com/datasets/alistairking/renewable-energy-consumption-in-the-u-s)  
**Dataset size:** 624 rows × 17 columns  

### Main Variables:
- **Temporal:** `Year`, `Month`  
- **Categorical:** `Sector` (Commercial, Electricity, Industrial, Residential, Transport)  
- **Energy Measures:**
  - Hydroelectric Power  
  - Solar Energy  
  - Wind Energy  
  - Geothermal Energy  
  - Biomass & Biofuels (Wood, Waste, Biodiesel, Renewable Diesel, etc.)

---

## BI Modeling (Star Schema)
The **star schema** structure enables efficient analysis and simplified navigation.

- **Fact Table:** `FactEnergyConsumption`  
  Contains quantitative measures (energy consumption values in GWh).

- **Dimension Tables:**
  - `Sectors`
  - `EnergySources`
  - `Time`

---

## Key Performance Indicators (KPIs)
| KPI | Definition | Formula | Frequency |
|------|-------------|----------|------------|
| Total Renewable Energy | Total renewable energy consumption | `SUM([Total Renewable Energy])` | Monthly / Annual |
| Solar Energy Share (%) | Share of solar energy | `SUM([Solar Energy]) / SUM([Total Renewable Energy]) * 100` | Monthly / Annual |
| Wind Energy Growth Rate (%) | Year-over-year growth in wind energy | `(SUM - LOOKUP(SUM, -1)) / LOOKUP(SUM, -1) * 100` | Annual |
| Total Bioenergy | Total biomass and biodiesel energy | `SUM([Biodiesel]) + SUM([Biomass Energy]) + SUM([Waste Energy])` | Monthly / Annual |
| Hydroelectric Power Share (%) | Share of hydroelectric power | `SUM([Hydroelectric Power]) / SUM([Total Renewable Energy]) * 100` | Monthly / Annual |

---

## Analytical Objectives
- Identify the **share of renewable energies** in total consumption.  
- Track **evolution by energy source** (solar, biomass, etc.).  
- Detect **seasonal and regional trends**.  
- Provide a **clear and interactive visualization** of energy consumption data.

---

## Tools and Methods
- **Tableau** – BI modeling and dashboard creation  
- **Power BI** *(optional)* – Visualization comparison  
- **Trello / Notion** – Agile task management  
- **Microsoft Teams** – Communication and collaboration  
- **Scrum methodology** – Sprint-based project organization

---

## Tableau Dashboards
The dashboards include:
- **Temporal evolution** of energy consumption  
- **Comparison by sector and energy source**  
- **Seasonal heatmaps**  
- **Sector ranking based on consumption**

---

## Expected Outcomes
- Clear visualization of the U.S. energy transition.  
- Identification of the most dynamic renewable energy sources.  
- Tracking of the growing share of renewables over time.

---

## License
Academic project – for educational purposes only.
