# Supervised Land Use Land Cover (LULC) Classification of Chiniot, Pakistan (1990–2023)

## Project Overview

This project presents a multi-temporal Land Use Land Cover (LULC) classification of Chiniot District, Pakistan, for the years 1990, 2000, 2013, and 2023. The study combines the cloud computing capabilities of Google Earth Engine (GEE) with the spatial analysis and cartographic tools of ArcGIS to evaluate land cover changes over a 33-year period.

The primary objective was to identify and quantify changes in major land cover classes, including Water, Vegetation, Urban Areas, and Barren Land, and to assess long-term landscape transformation driven by urbanization and agricultural expansion.

---

## Objectives

* Classify major land cover types for four different years (1990, 2000, 2013, and 2023).
* Analyze temporal changes in land use and land cover patterns.
* Compare the effectiveness of Google Earth Engine and ArcGIS in LULC workflows.
* Produce high-quality classification maps and change analysis outputs.

---

## Study Area

**Location:** Chiniot District, Punjab, Pakistan

Chiniot is characterized by agricultural land, urban settlements, riverine landscapes, and barren areas. Rapid population growth and development have significantly influenced land cover dynamics over the past three decades.

---

## Data Sources

### Satellite Data

| Year | Satellite          |
| ---- | ------------------ |
| 1990 | Landsat 5 TM       |
| 2000 | Landsat 7 ETM+     |
| 2013 | Landsat 8 OLI      |
| 2023 | Landsat 8 OLI/TIRS |

### Additional Data

* Administrative boundary of Chiniot District
* Training samples for supervised classification
* Spectral indices derived from Landsat imagery

---

## Software and Tools

### Google Earth Engine (GEE)

Used for:

* Satellite image acquisition
* Cloud masking
* Image pre-processing
* Band combination
* Spectral index calculation
* Data export

### ArcGIS

Used for:

* Training sample preparation
* Supervised classification
* Accuracy assessment
* Post-classification refinement
* Map production and visualization

---

## Methodology

### 1. Image Pre-processing

Satellite imagery was obtained from Landsat archives and pre-processed using Google Earth Engine.

The following steps were performed:

* Cloud filtering and masking
* Image compositing
* Study area clipping
* Band selection

### 2. Spectral Indices Calculation

The following indices were generated to improve class separability:

#### NDVI (Normalized Difference Vegetation Index)

Used to identify vegetation cover.

#### NDWI (Normalized Difference Water Index)

Used to detect water bodies.

#### NDBI (Normalized Difference Built-up Index)

Used to identify urban and built-up areas.

### 3. Training Data Collection

Representative training samples were created in ArcGIS for the following classes:

* Water
* Vegetation
* Urban
* Barren Land

### 4. Supervised Classification

A Maximum Likelihood Classification approach was applied to classify the imagery into four land cover categories.

### 5. Change Detection Analysis

Classified maps from different years were compared to identify temporal changes and land cover transitions.

---

## Land Cover Classes

| Class      | Description                                 |
| ---------- | ------------------------------------------- |
| Water      | Rivers, canals, ponds, and reservoirs       |
| Vegetation | Agricultural land, forests, and green areas |
| Urban      | Built-up and developed areas                |
| Barren     | Exposed soil, sand, and uncultivated land   |

---

## Results

The analysis revealed significant land cover changes between 1990 and 2023.

### Key Findings

* Urban areas expanded substantially over the study period.
* Vegetation cover decreased, particularly around expanding settlements.
* Water bodies exhibited minor spatial fluctuations.
* Barren land declined due to agricultural development and urban growth.

These results indicate increasing human influence on the landscape and highlight the importance of sustainable land management practices.

---

## Project Outputs

* LULC Classification Map (1990)
* LULC Classification Map (2000)
* LULC Classification Map (2013)
* LULC Classification Map (2023)
* Land Cover Change Analysis
* Area Statistics Tables
* Accuracy Assessment Results
* Final Report

---

## Repository Structure

```text
├── Data
├── Maps
├── Results
├── GEE_Scripts
├── ArcGIS_Project
├── Figures
└── README.md
```

---

## Applications

This project can support:

* Urban Planning
* Environmental Monitoring
* Agricultural Assessment
* Resource Management
* Land Change Studies
* Remote Sensing Research

---

## Author

Rohma Shakoor

BS Space Science (GIS & Remote Sensing)

University of the Punjab

---

## License

This project is available for academic, educational, and research purposes.
