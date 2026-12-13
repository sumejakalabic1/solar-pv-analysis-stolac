
# Solar PV Energy Analysis & Preliminary System Design

**Location:** Stolac, Bosnia and Herzegovina  
**Field:** Electrical Power Engineering  
**Tools:** PVGIS, Microsoft Excel  
**Project type:** Independent student engineering project

## Project Overview

This project presents an independent photovoltaic energy analysis and preliminary system design for a selected location in Stolac, Bosnia and Herzegovina.

The study investigates solar energy production, module orientation optimization, terrain shading, and the electrical compatibility of selected photovoltaic modules and an inverter.

The objective was not only to estimate electricity generation, but also to understand the practical engineering decisions involved in designing a small-scale photovoltaic system.

## Key Results

| Parameter | Result |
|---|---|
| Reference PV system | 5.0 kWp |
| Candidate installed DC capacity | 5.4 kWp |
| Selected PV modules | 12 × Trina Solar 450 Wp |
| Candidate inverter | Sungrow SG5.0RS, 5 kW AC |
| Proposed configuration | 2 strings × 6 modules |
| Reference annual energy | 6,629.11 kWh |
| Candidate annual energy (35° / 0°) | 7,159.44 kWh |
| Candidate annual energy (36° / +14°) | 7,220.38 kWh |
| Orientation optimization improvement | 0.85% |

*Annual energy values are PVGIS simulation estimates and do not represent measured production or a fully validated device-specific inverter simulation.*
## Analysis Visualizations

### Monthly Energy Production
![Monthly PV Energy Production](monthly-energy.png)

### Tilt Angle Optimization
![Tilt Angle Analysis](tilt-analysis.png)

### Terrain Horizon and Solar Paths
![Terrain Horizon Analysis](horizon-analysis.png)

## Engineering Analysis

### 1. Solar Energy Assessment
- Monthly and annual electricity production
- Solar irradiation analysis
- Specific energy yield and capacity factor

### 2. Orientation Optimization
- Tilt angles evaluated: 20°, 25°, 30°, 35°, 40°, 45°
- Azimuth angles evaluated: −90°, −45°, 0°, +45°, +90°
- Joint PVGIS optimization: 36° tilt and +14° azimuth

### 3. Terrain Horizon Analysis
- Assessment of the calculated terrain horizon using PVGIS data
- Comparison with winter and summer solstice solar paths
- Identification of potential morning shading due to elevated eastern and southeastern terrain

### 4. Preliminary Electrical Design
- Selection of PV module capacity and number of modules
- Comparison of series-string configurations
- Open-circuit voltage checks at low temperatures
- Current compatibility checks
- Assessment of temperature-related performance and MPPT voltage limitations

## Main Engineering Challenge

Connecting 12 selected PV modules in one series string would exceed the candidate inverter's maximum DC input voltage of 600 V.

A configuration with two independent strings of six modules, each assigned to a separate MPPT input, was therefore proposed.

This configuration satisfies the evaluated voltage and current constraints under the tested conditions, although complete operating-temperature compatibility remains subject to verification.

## Project Limitations

This is a preliminary engineering study, not an installation-ready electrical design.

Detailed site surveys, local shading measurements, final inverter compatibility verification, protection design, grid connection approvals, and economic feasibility remain outside the completed scope.

## Project Files
- [View Engineering Report (PDF)](Stolac_Solar_PV_Engineering_Report.pdf) — Complete technical report, methodology, results, and conclusions.

- [Download Excel Analysis](Stolac_Solar_PV_Analysis.xlsx) — PVGIS simulations, calculations, orientation optimization, terrain horizon analysis, and PV system design.

- **Excel workbook:** PVGIS data, calculations, comparisons, and engineering analysis
- **Engineering report:** Detailed methodology, technical results, assumptions, and conclusions

## Technical References

- [European Commission PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/en/)
- Trina Solar Vertex S+ technical documentation
- Sungrow SG5.0RS technical documentation

---

**Author:** Sumeja Kalabić  
Electrical Power Engineering Student  
University of Sarajevo — Faculty of Electrical Engineering  
December 2026
