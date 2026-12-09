# Porto Alegre Flood Mapping and Infrastructure Exposure Analysis

**Location:** Porto Alegre, Rio Grande do Sul, Brazil  
**Project type:** Geographic Information Systems (GIS) and Spatial Analysis  
**Software:** QGIS  
**Flood event:** May 2024 Rio Grande do Sul Floods  
**Primary focus:** Flood extent mapping and infrastructure exposure assessment

---

## 1. Project Overview

This project examines flood-affected areas in Porto Alegre, Rio Grande do Sul, Brazil, following the severe flooding that occurred in May 2024.

Using NASA OPERA satellite-derived flood data and OpenStreetMap infrastructure data, the project identifies areas affected by floodwater and assesses the exposure of buildings and road networks.

The analysis was conducted in QGIS, demonstrating the application of geospatial data processing, raster interpretation, spatial analysis and cartographic visualisation.

## 2. Project Objectives

- Map flood-affected areas within Porto Alegre.
- Visualise the spatial distribution of floodwater.
- Identify buildings intersecting the mapped flood extent.
- Assess road network exposure to floodwater.
- Calculate the extent of mapped flooding within the municipality.
- Produce maps communicating flood extent and infrastructure exposure.

## 3. Study Area

The study area is Porto Alegre, the capital city of Rio Grande do Sul state in southern Brazil.

The city experienced significant flooding during the May 2024 disaster, making it a suitable area for examining the spatial relationship between flood extent and urban infrastructure.

## 4. Data Sources

| **Dataset** | **Source** | **Purpose** |
|---|---|---|
| Flood extent raster | NASA OPERA DSWx-HLS Level-3 flood mosaic, distributed through Zenodo | Mapping floodwater |
| Buildings | OpenStreetMap | Building exposure assessment |
| Roads | OpenStreetMap | Road exposure assessment |
| Municipal boundary | Brazilian Institute of Geography and Statistics (IBGE) | Defining the study area |
| Supporting spatial data | Project datasets | Spatial processing and analysis |

### Flood Dataset Details

The flood raster used in this project is `During_Flood_Mosaic.tif`, part of the **OPERA DSWx-HLS Flood Extent Mosaics for the 2024 Rio Grande do Sul Floods** dataset.

- **Product:** OPERA Level-3 Dynamic Surface Water Extent from Harmonized Landsat Sentinel-2 (DSWx-HLS).
- **Flood acquisition period:** 5–7 May 2024.
- **Satellite inputs:** Harmonized Landsat Sentinel-2 (HLS).
- **Spatial resolution:** 30 metres.
- **Raster format:** GeoTIFF.
- **Coordinate reference system:** EPSG:32622 (WGS 84 / UTM zone 22N).
- **Dataset DOI:** [10.5281/zenodo.21430962](https://doi.org/10.5281/zenodo.21430962).

The mosaic was generated from NASA OPERA DSWx-HLS products using the OPERA ArcGIS Pro Toolbox workflow. The dataset is provided as supporting material for the May 2024 Rio Grande do Sul flood mapping example.

## 5. Methodology

The analysis was completed in QGIS through the following stages:

1. **Data preparation:** Loaded and organised NASA OPERA flood data, infrastructure datasets and municipal boundary data.
2. **Flood mapping:** Processed flood data to identify and visualise mapped floodwater.
3. **Municipal boundary selection:** Identified and extracted the Porto Alegre municipal boundary.
4. **Flood extent analysis:** Clipped flood polygons to the municipal boundary and dissolved overlapping polygons to calculate the unique mapped flooded area.
5. **Building exposure assessment:** Clipped building data to the municipality and identified building features intersecting the dissolved flood extent.
6. **Road exposure assessment:** Prepared the municipal road network, identified road features intersecting the flood extent, and clipped the road network against the dissolved flood extent to calculate the actual road length within mapped floodwater.
7. **Cartographic presentation:** Designed the final flood exposure and infrastructure analysis maps.

## 6. Key Findings

The municipal flood analysis produced the following results:

| **Indicator** | **Result** |
|---|---:|
| Municipal area | 495.98 km² |
| Unique mapped flooded area | 70.04 km² |
| Municipal area flooded | 14.12% |
| Building features within municipality | 97,520 |
| Exposed building features | 3,861 |
| Building exposure rate | 3.96% |
| Total municipal road network length | 1,206.27 km |
| Road length within mapped flood extent | Approximately 26 km |
| Road exposure rate | Approximately 2.16% |

**Interpretation:** The results indicate that approximately 14.12% of Porto Alegre's mapped municipal area falls within the mapped flood extent. The building and road results represent spatial exposure based on the available datasets, not verified physical damage.

Building exposure represents mapped building features intersecting the flood extent. Road exposure is based on the actual road portions clipped to the mapped flood extent.

## 7. Maps and Visual Outputs

### 7.1 Original Flood Exposure Map

This map presents the mapped flood extent and its geographical distribution within the study area.

[Original Porto Alegre Flood Exposure Map](https://github.com/mwobs/Porto_Alegre_Flood_Mapping_Project/blob/main/04_Documentation/Screenshots/Porto_Alegre_Flood_Exposure_Map.png) ([View image](https://github.com/mwobs/Porto_Alegre_Flood_Mapping_Project/raw/main/04_Documentation/Screenshots/Porto_Alegre_Flood_Exposure_Map.png))

### 7.2 Infrastructure Exposure Map

This updated map highlights the relationship between the mapped flood extent, exposed buildings and affected road infrastructure within Porto Alegre.

[Porto Alegre Infrastructure Exposure Map](https://github.com/mwobs/Porto_Alegre_Flood_Mapping_Project/blob/main/03_Maps_and_Exports/Porto_Alegre_Infrastructure_Exposure_Map.png) ([View image](https://github.com/mwobs/Porto_Alegre_Flood_Mapping_Project/raw/main/03_Maps_and_Exports/Porto_Alegre_Infrastructure_Exposure_Map.png))

**Download the maps:**

- [Download the Infrastructure Exposure Map (PDF)](https://github.com/mwobs/Porto_Alegre_Flood_Mapping_Project/blob/main/03_Maps_and_Exports/Porto%20Alegre%20Infrastructure%20Exposure%20Map.pdf)
- [View the Infrastructure Exposure Map (PNG)](https://github.com/mwobs/Porto_Alegre_Flood_Mapping_Project/blob/main/03_Maps_and_Exports/Porto_Alegre_Infrastructure_Exposure_Map.png)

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
│   ├── Porto Alegre Infrastructure Exposure Map.pdf
│   └── Porto_Alegre_Infrastructure_Exposure_Map.png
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
- Spatial analysis and geoprocessing
- Flood extent mapping
- Infrastructure exposure assessment
- OpenStreetMap data handling
- Coordinate reference systems and reprojection
- Area and length calculations
- Cartographic design
- Geospatial data organisation

## 10. Project Limitations

This project provides a spatial exposure assessment based on the available flood and infrastructure datasets.

The mapped exposure should not be interpreted as verified building damage, actual flood depth, or confirmed road inaccessibility. Results depend on the accuracy, resolution and temporal coverage of the input datasets.

The source flood mosaic represents peak inundation conditions for 5–7 May 2024. It is a supporting flood-mapping dataset and should not be interpreted as a complete record of all flooding throughout the event.

Building exposure represents mapped building features intersecting the flood extent. Road exposure represents mapped road portions within the flood extent.

Some large source and intermediate GeoPackage datasets are retained in the local project but excluded from this GitHub repository to keep the repository manageable. The repository includes selected final analysis outputs and supporting municipal boundary data. Reproducing the complete analysis may require obtaining the original source datasets and regenerating intermediate outputs.

## 11. References

1. Munasinghe, D., Handwerger, A., Frasson, R. P. M., Bonnema, M., Jones, J., Chan, S., Cohen, S., & Bekaert, D. (2026). *OPERA DSWx-HLS Flood Extent Mosaics for the 2024 Rio Grande do Sul Floods*. Zenodo. https://doi.org/10.5281/zenodo.21430962

2. NASA Jet Propulsion Laboratory. *OPERA Dynamic Surface Water Extent from Harmonized Landsat Sentinel-2 (DSWx-HLS).* https://www.jpl.nasa.gov/go/opera/products/

3. Instituto Brasileiro de Geografia e Estatística (IBGE). *Brazilian Municipal Geographic Data.*

4. OpenStreetMap contributors. *OpenStreetMap.* https://www.openstreetmap.org/

## 12. Conclusion

This project demonstrates how GIS and NASA OPERA satellite-derived flood information can be combined with open-source infrastructure data to examine the potential exposure of urban buildings and road networks to flooding.

It highlights the value of geospatial analysis in disaster mapping, urban planning and risk assessment.

---

**Developed using QGIS | GIS Portfolio Project**
