# Porto Alegre Flood Mapping and Infrastructure Exposure Analysis

**Location:** Porto Alegre, Rio Grande do Sul, Brazil  
**Project type:** Geographic Information Systems (GIS) and Spatial Analysis  
**Software:** QGIS  
**Flood event:** May 2024 Rio Grande do Sul Floods  
**Primary focus:** Flood extent mapping and infrastructure exposure assessment

---

## 1. Project Overview

This project examines flood-affected areas in Porto Alegre, Rio Grande do Sul, Brazil, following the severe flooding that occurred in May 2024.

Using satellite-derived flood data and OpenStreetMap infrastructure data, the project identifies areas affected by floodwater and assesses the exposure of buildings and road networks.

The analysis was conducted in QGIS, demonstrating the application of geospatial data processing, spatial analysis, raster interpretation and cartographic visualisation.

## 2. Project Objectives

- Map flood-affected areas within Porto Alegre.
- Visualise the spatial distribution of floodwater.
- Identify buildings located within the mapped flood extent.
- Assess road network exposure to floodwater.
- Produce a final flood exposure map for visual interpretation.

## 3. Study Area

The study area is Porto Alegre, the capital city of Rio Grande do Sul state in southern Brazil.

The city experienced significant flooding during the May 2024 disaster, making it a suitable area for examining the spatial relationship between flood extent and urban infrastructure.

## 4. Data Sources

| Dataset | Source | Purpose |
|---|---|---|
| Flood extent raster | NASA | Mapping floodwater |
| Buildings | OpenStreetMap | Building exposure assessment |
| Roads | OpenStreetMap | Road exposure assessment |
| Supporting spatial data | Project datasets | Study area and spatial reference |

## 5. Methodology

The analysis was completed in QGIS through the following stages:

1. **Data preparation:** Loaded and organised satellite flood data and OpenStreetMap datasets.
2. **Flood mapping:** Used the flood raster to identify and visualise affected areas.
3. **Building assessment:** Examined buildings in relation to the mapped flood extent.
4. **Road assessment:** Analysed road networks in relation to flood-affected areas.
5. **Spatial processing:** Prepared and refined the relevant spatial layers for the exposure assessment.
6. **Cartographic presentation:** Designed the final flood exposure map.

## 6. Key Outputs

The project produced:

- Flood water polygons.
- Porto Alegre building datasets.
- Flood-exposed building datasets.
- Porto Alegre road datasets.
- Flood-exposed road datasets.
- Final flood exposure map in PDF format.

## 7. Final Map Preview

![Porto Alegre Flood Exposure Map](04_Documentation/Screenshots/Porto_Alegre_Flood_Exposure_Map.png)

**Final map:** [View or download the PDF map](03_Maps_and_Exports/Porto%20Alegre%20Flood%20Exposure%20Map%20Final.pdf)

## 8. Project Folder Structure

```text
Porto_Alegre_Flood_Mapping_Project/
│
├── 01_QGIS_Project/
│   └── Brazil_Flood_Infrastructure.qgz
│
├── 02_Data/
│   ├── 01_NASA_Flood_Data/
│   ├── 02_OpenStreetMap_Data/
│   ├── 03_Building_Data/
│   ├── 04_Road_Data/
│   └── 05_Flood_Analysis_Outputs/
│
├── 03_Maps_and_Exports/
│   └── Porto Alegre Flood Exposure Map Final.pdf
│
├── 04_Documentation/
│   └── Screenshots/
│       └── Porto_Alegre_Flood_Exposure_Map.png
│
├── .gitignore
└── README.md
```

## 9. Skills Demonstrated

- QGIS and GIS project management
- Raster data visualisation
- Vector data processing
- Spatial analysis
- Flood extent mapping
- Infrastructure exposure assessment
- OpenStreetMap data handling
- Cartographic design
- Geospatial data organisation

## 10. Project Limitations

This project provides a spatial exposure assessment based on the available flood and infrastructure datasets.

The mapped exposure should not be interpreted as verified building damage, actual flood depth, or confirmed road inaccessibility. Results depend on the accuracy, resolution and temporal coverage of the input datasets.

Some large GeoPackage datasets are retained locally but excluded from this GitHub repository because they exceed GitHub's individual file size limit. These datasets are required for full reproduction of the QGIS project.

## 11. Conclusion

This project demonstrates how GIS and satellite-derived flood information can be combined with open-source infrastructure data to examine the potential exposure of urban buildings and road networks to flooding.

It highlights the value of geospatial analysis in disaster mapping, urban planning and risk assessment.

---

**Developed using QGIS | GIS Portfolio Project**
