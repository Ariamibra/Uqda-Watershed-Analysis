Uqda Watershed – Terrain and Hydrological Analysis

Project Overview

An independent GIS project involving terrain and hydrological analysis of the watershed draining toward Rumaidh Dam (locally known as Uqda Dam), near Ha’il, Saudi Arabia.

The project applies DEM-based spatial analysis to characterize watershed topography, terrain conditions, drainage patterns, and flow accumulation using ArcGIS Pro.

Study Area

• Location: Uqda, Ha’il Region, Saudi Arabia
• Watershed Area: 16.70 km²
• Elevation Range: 1,102.88–1,490.95 m

Data Sources and Spatial Reference

• Elevation Dataset: Copernicus DEM GLO-30 (DSM)
• Data Attribution: © ESA / Airbus, derived from TanDEM-X; accessed via OpenTopography.
• Spatial Resolution: Approximately 30 m
• Coordinate Reference System: WGS 1984 UTM Zone 37N (EPSG:32637)

Methodology

The workflow was developed and executed using ArcGIS Pro and ArcGIS ModelBuilder.

The main processing stages included:

1. DEM Preparation: Data preparation, projection, and clipping to the study area.
2. Hydrological Conditioning: Sink filling to prepare the elevation surface for hydrological processing.
3. Flow Direction: Derivation of flow direction using the D8 algorithm.
4. Flow Accumulation: Calculation of upstream contributing cells.
5. Watershed Delineation: Pour point snapping using a 90 m search distance, followed by watershed boundary delineation.
6. Drainage Network Extraction: Stream extraction using a 1,000-cell flow accumulation threshold, followed by Strahler stream ordering.
7. Terrain Analysis: Slope and aspect derivation and classification.
8. Elevation Classification: Division of watershed elevation into five classes.
9. Hypsometric Analysis: Construction of a hypsometric curve using 20 equal-interval elevation zones.
10. Flow Accumulation Visualization: Logarithmic transformation of flow accumulation values, computed as Log10(Flow Accumulation + 1), to improve spatial visualization.

Key Results

• Watershed Area: 16.70 km²
• Total Watershed Cells: 18,983 cells
• Total Extracted Stream Length: 11.85 km
• Extracted Stream Segments: 9
• Strahler Stream Orders: 1–3
• Drainage Density: 0.709 km/km²
• Hypsometric Integral (HI): 0.40
• Maximum Flow Accumulation: 18,982 contributing cells
• Maximum Log-Transformed Flow Accumulation: 4.27836 (Log10[FA + 1])

## Project Outputs

The project produced the following analytical and cartographic outputs:

* [Analytical Maps (PDF)](Uqda_Analytical_Maps.pdf)
* [Complete ModelBuilder Workflow (SVG)](Uqda_Hydrology_Model.svg)
* [Exported Python Script (ArcPy)](Uqda_Hydrology_Model.py)
Software and Tools

• ArcGIS Pro 3.7.1
• ArcGIS ModelBuilder
• Python / ArcPy
• Spatial Analyst Tools

Project Scope and Limitations

This project focuses on DEM-derived terrain and hydrological characteristics within a single watershed, using elevation data at approximately 30 m spatial resolution.

The Copernicus GLO-30 dataset is a Digital Surface Model (DSM), meaning that surface features such as vegetation and buildings may influence elevation values.

The extracted drainage network and calculated drainage density are dependent on the selected flow accumulation threshold of 1,000 cells. Stream counts are based on extracted line segments. Therefore, drainage density should be interpreted in the context of the selected extraction threshold.

The analysis is based on terrain-derived hydrological modelling and does not constitute a calibrated flood simulation, measured stream discharge assessment, or dam storage capacity evaluation.

Author

Aryam Alsaidi
GIS Graduate | Geospatial Analysis

* Email: [ariam.gis@outlook.com](mailto:ariam.gis@outlook.com)
* Portfolio: [GIS Portfolio](https://ariamibra.github.io/Portfolio.io/)
