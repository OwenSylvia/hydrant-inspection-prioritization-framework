# Hydrant Inspection Prioritization Framework

## Santa Barbara County, California

A GIS-based infrastructure intelligence project developed in QGIS to identify priority hydrants for inspection and maintenance using hydrant performance data, wildfire hazard exposure, and population impact metrics.

---

## Project Overview

Small water agencies often face limited resources for infrastructure inspection and maintenance. This project demonstrates how GIS can support data-driven decision making by identifying hydrants that should receive priority attention based on multiple risk factors.

The framework integrates:

- Hydrant flow capacity
- Wildfire hazard exposure
- Population impact
- Spatial analysis and risk scoring

The result is a prioritization model that supports proactive inspection planning and infrastructure management.

---

## Final Map

![Priority Inspection Framework](images/hydrant-prioritization-layout.png)

---

## Interactive Web Map

Explore the interactive web map:

➡️ **[Open Web Map](maps/webmap/index.html)**

The interactive map allows users to:

- Explore priority inspection hydrants
- View wildfire hazard zones
- Examine hydrant flow information
- Investigate priority scores

---

## Methodology

### 1. Asset Inventory

Loaded and analyzed approximately 2,000 hydrants within Santa Barbara County.

### 2. Hydrant Performance Analysis

Hydrant flow rate information was analyzed to determine infrastructure importance.

### 3. Wildfire Risk Assessment

CAL FIRE Fire Hazard Severity Zones were integrated through spatial joins to identify hydrants located within wildfire-prone areas.

### 4. Population Impact Analysis

2020 U.S. Census Block Group population data was incorporated to account for community impact and service demand.

### 5. Prioritization Model

A multi-factor scoring framework was developed to identify hydrants requiring prioritized inspection and maintenance.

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

Incorporating population impact significantly expanded the set of priority inspection hydrants, demonstrating how community-level considerations can influence infrastructure management decisions.

---

## Technologies Used

- QGIS
- qgis2web
- GitHub Pages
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
- Infrastructure Asset Management
- Spatial Data Integration
- Risk Assessment
- Web Mapping
- Public Sector GIS Applications
- Decision Support Systems

---

## Future Enhancements

Potential future improvements include:

- FEMA flood hazard integration
- Asset age and condition data
- Maintenance history analysis
- Inspection route optimization
- Utility network analysis

---

## Author

**Owen Sylvia**

GIS Analysis & Cartography

Software: QGIS & qgis2web

Project Focus: Infrastructure Asset Management, Wildfire Risk Assessment, and Inspection Prioritization

---
