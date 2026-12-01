# Hydrant Inspection Prioritization Framework

## Santa Barbara County, California

A GIS-based infrastructure intelligence project developed in QGIS to identify priority hydrants for inspection and maintenance using hydrant performance data, wildfire hazard exposure, and population impact metrics.

![Final Map](Priority%20Inspection%20Framework.png)

---

## Project Overview

Small water agencies often face limited resources for infrastructure inspection and maintenance. This project demonstrates how GIS can support data-driven decision-making by identifying hydrants that should receive priority attention based on infrastructure performance, environmental risk, and community impact.

The framework integrates:

- Hydrant flow capacity
- Wildfire hazard exposure
- Population impact
- Spatial analysis and risk scoring

The result is a prioritization model designed to support proactive inspection planning and infrastructure management.

---

## Interactive Web Map

Explore the interactive web map:

➡️ **[Launch Interactive Web Map](https://owensylvia.github.io/hydrant-inspection-prioritization-framework/)**

The interactive map allows users to:

- Explore priority inspection hydrants
- View wildfire hazard zones
- Examine hydrant flow information
- Investigate prioritization scores

---

## Methodology

### 1. Asset Inventory

Loaded and analyzed approximately 2,000 hydrants within Santa Barbara County using publicly available infrastructure data.

### 2. Hydrant Performance Analysis

Hydrant flow rate information was assessed to evaluate infrastructure importance.

Flow-based inspection scores were assigned using the following framework:

| Flow Rate (GPM) | Score |
|---------------|-------|
| <500 | 1 |
| 500-749 | 2 |
| 750-999 | 3 |
| 1000-1499 | 4 |
| ≥1500 | 5 |

### 3. Wildfire Risk Assessment

CAL FIRE Fire Hazard Severity Zones were integrated through spatial joins to identify hydrants located within wildfire-prone areas.

Wildfire risk scores were assigned as follows:

| Hazard Zone | Score |
|------------|-------|
| Coastal | 1 |
| Coastal Interior | 3 |
| Foothill Zone | 4 |
| Extreme Foothill Zone | 5 |

### 4. Population Impact Analysis

2020 U.S. Census Block Group data was incorporated to account for community impact and service demand.

Population scores were assigned using the following framework:

| Population | Score |
|-----------|-------|
| <1,500 | 1 |
| 1,500-2,999 | 2 |
| ≥3,000 | 3 |

### 5. Prioritization Model

A multi-factor scoring framework was developed to identify hydrants requiring prioritized inspection and maintenance.

**Final Priority Score**

```text
Hydrant Performance Score
+ Wildfire Exposure Score
+ Population Impact Score
```
Priority scores were visualized using graduated symbology to evaluate the spatial distribution of hydrant risk across the study area. The resulting priority map was used to identify clusters of high-priority assets and support the selection of priority inspection hydrants.

---

## Key Findings

| Metric | Result |
|----------|----------|
| Hydrants Analyzed | ~2,000 |
| Hydrants with Flow Data | 1,845 |
| Average Flow Rate | 1,119 GPM |
| Original Critical Hydrants | 66 |
| Population-Adjusted Priority Hydrants | 170 |

### Key Insight

The original infrastructure risk model identified 66 critical hydrants using flow capacity and wildfire exposure. After incorporating population impact metrics, the framework identified 170 priority inspection hydrants, demonstrating how community-level considerations can influence infrastructure maintenance decisions.

---

## Technologies Used

- QGIS
- qgis2web
- GitHub Pages
- Spatial Analysis
- Spatial Joins
- Attribute Analysis
- Cartographic Design
- Infrastructure Risk Modeling

---

## Data Sources

- Santa Barbara Hydrant Inventory
- CAL FIRE Fire Hazard Severity Zones
- U.S. Census Block Groups (2020)

---

## Skills Demonstrated

- GIS Analysis
- Cartography
- Spatial Analysis
- Infrastructure Asset Management
- Environmental Risk Assessment
- Geospatial Data Integration
- Decision Support Systems
- Web Mapping
- Public Sector GIS Applications

---
---

## Author

**Owen Sylvia**

Infrastructure Analysis & Cartography

**Software:** QGIS & qgis2web  
**Data Sources:** Santa Barbara Hydrant Inventory, CAL FIRE Fire Hazard Zones, U.S. Census Block Groups  
**CRS:** WGS 84 (EPSG:4326)
