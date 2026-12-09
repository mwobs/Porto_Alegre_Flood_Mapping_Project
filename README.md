# Porto Alegre Flood Mapping and Infrastructure Exposure Analysis

**Vivian Mukiri Mwobobia** | GIS and Spatial Analysis | QGIS

## Key Results at a Glance

- **70.04 km²** of mapped floodwater within Porto Alegre's municipal boundary.
- **14.12%** of the municipality's area (70.04 km² out of 495.98 km²) falls within the mapped flood extent.
- **3,861 of 97,520** mapped building features (3.96%) intersect the flood extent.
- **Approximately 26 km of 1,206.27 km** of the municipal road network (approximately 2.16%) lies within the mapped flood extent.

**Data sources:** NASA OPERA DSWx-HLS flood mosaic, OpenStreetMap and IBGE municipal geographic data.

*These figures describe spatial exposure based on mapped floodwater. They do not represent verified structural damage, flood depth or confirmed road closures.*

---

## 1. Project Overview

In May 2024, severe flooding affected Rio Grande do Sul, Brazil, with Porto Alegre, the state capital, among the affected urban areas.

This project uses satellite-derived flood information from NASA's OPERA Dynamic Surface Water Extent from Harmonized Landsat and Sentinel-2 (DSWx-HLS) product, together with OpenStreetMap infrastructure data and official municipal boundaries from the Brazilian Institute of Geography and Statistics (IBGE).

The analysis identifies the mapped flood extent within Porto Alegre and examines its spatial overlap with buildings and the road network.

The project was developed entirely in QGIS and demonstrates practical application of raster and vector processing, spatial analysis, coordinate reference systems, geoprocessing and cartographic design.

## 2. Project Objectives

- Map the extent of the May 2024 flooding within Porto Alegre.
- Visualise the spatial distribution of mapped floodwater.
- Identify building features intersecting the mapped flood extent.
- Measure the actual road network length falling within the flood extent.
- Calculate the proportion of the municipality covered by mapped flooding.
- Assess the spatial exposure of buildings and roads.
- Produce clear maps communicating flood extent and infrastructure exposure.

## 3. Study Area

**Location:** Porto Alegre, Rio Grande do Sul, Brazil.

Porto Alegre is the capital of Rio Grande do Sul, a state in southern Brazil. The city was affected by the severe flooding that occurred across the state in May 2024.

The municipal boundary was obtained from IBGE geographic data and used to define the study area. All final exposure measurements were restricted to the municipal boundary.

## 4. Data Sources

| Dataset | Source | Purpose |
|---|---|---|
| Flood extent raster | NASA OPERA DSWx-HLS flood mosaic, distributed through Zenodo | Mapping floodwater |
| Buildings | OpenStreetMap contributors | Building exposure assessment |
| Roads | OpenStreetMap contributors | Road exposure assessment |
| Municipal boundary | Brazilian Institute of Geography and Statistics (IBGE) | Defining the study area |

### Flood Dataset Details

The flood raster used in this project is part of the *OPERA DSWx-HLS Flood Extent Mosaics for the 2024 Rio Grande do Sul Floods* dataset.

- **File:** `During_Flood_Mosaic.tif`
- **Product:** OPERA Level-3 Dynamic Surface Water Extent from Harmonized Landsat Sentinel-2 (DSWx-HLS).
- **Acquisition period:** 5–7 May 2024.
- **Spatial resolution:** 30 metres.
- **Format:** GeoTIFF.
- **Source CRS:** EPSG:32622 (WGS 84 / UTM zone 22N).
- **Dataset DOI:** [10.5281/zenodo.21430962](https://doi.org/10.5281/zenodo.21430962).

The flood mosaic was used to identify mapped water extent and support the subsequent infrastructure exposure analysis.

## 5. Methodology

The analysis followed a series of data preparation, geoprocessing and spatial measurement steps.

### 5.1 Data Preparation

- Loaded the NASA OPERA flood raster, OpenStreetMap building and road layers, and IBGE municipal boundary data into QGIS.
- Inspected the source coordinate reference systems and prepared the datasets for spatial analysis.
- Reprojected road data to EPSG:32722 (WGS 84 / UTM zone 22S) for road-length calculations.

### 5.2 Flood Mapping and Boundary Selection

- Processed the flood raster to identify mapped floodwater.
- Selected the Porto Alegre municipal polygon from the IBGE municipal boundary dataset using the municipality name field.
- Exported the selected polygon as a separate study-area layer.
- Clipped the flood polygons to the municipal boundary.

### 5.3 Flood Extent Analysis

The clipped flood dataset contained overlapping polygons. Summing their individual areas would have resulted in double-counting in locations where polygons overlapped.

To avoid this, the Dissolve operation was applied to combine the flood polygons into a single geometry.

The resulting dissolved layer was used to calculate the unique mapped flooded area within Porto Alegre.

### 5.4 Building Exposure Analysis

- Clipped the OpenStreetMap building layer to the Porto Alegre municipal boundary.
- Used the Extract by Location operation to identify buildings intersecting the dissolved flood extent.
- Counted the resulting building features and calculated their proportion of the total mapped buildings within the municipality.

A building was counted as exposed if any part of its geometry intersected the mapped flood extent.

### 5.5 Road Exposure Analysis

- Clipped the OpenStreetMap road network to the Porto Alegre municipal boundary.
- Used Extract by Location to identify road features intersecting the dissolved flood extent.
- Applied the Clip operation using the dissolved flood extent as the overlay layer to isolate the actual portions of roads within mapped floodwater.
- Used the road sections clipped to the flood extent to calculate lengths in kilometres and sum the results.

This distinction is important: selecting roads that intersect floodwater identifies entire road features, while clipping them against the flood extent measures only the portions falling inside it.

### 5.6 Cartographic Design

Designed the final QGIS print layout to communicate:

- The mapped flood extent.
- Building features intersecting floodwater.
- Road sections within the mapped flood extent.
- The geographical location and scale of the study area.
- Key exposure statistics.

The final maps were exported in PNG and PDF formats.

## 6. Results and Findings

### 6.1 Flood Extent

| Indicator | Result |
|---|---:|
| Municipal area | 495.98 km² |
| Unique mapped flooded area | 70.04 km² |
| Municipal area within mapped flood extent | 14.12% |

The dissolved flood geometry produced a unique mapped flooded area of 70.04 km².

This represents approximately 14.12% of Porto Alegre's municipal area.

### 6.2 Building Exposure

| Indicator | Result |
|---|---:|
| Building features within municipality | 97,520 |
| Building features intersecting flood extent | 3,861 |
| Building exposure rate | 3.96% |

A total of 3,861 building features intersected the mapped flood extent, representing approximately 3.96% of the building features within the municipality.

The result measures spatial intersection and does not confirm that the buildings experienced structural damage.

### 6.3 Road Exposure

| Indicator | Result |
|---|---:|
| Total municipal road network length | 1,206.27 km |
| Road length within mapped flood extent | Approximately 26 km |
| Road exposure rate | Approximately 2.16% |

Approximately 26 km of the municipal road network fell within the mapped flood extent.

The calculation was based on clipped road sections rather than the full lengths of roads that merely intersected floodwater.

### 6.4 Interpretation of Findings

The results show that approximately 14.12% of Porto Alegre's municipal area fell within the mapped flood extent.

The proportions of mapped buildings and roads intersecting floodwater were lower, at approximately 3.96% and 2.16%, respectively.

This difference suggests that floodwater did not overlap uniformly with the mapped infrastructure. Some flooded areas may contain open or less densely developed land. However, land use and population distribution were not independently analysed in this project, so this interpretation would require further investigation.

## 7. Maps and Visualisations

### 7.1 Original Flood Exposure Map

This map presents the mapped flood extent within Porto Alegre and provides an overview of its geographical distribution.

![Original Porto Alegre Flood Exposure Map](https://raw.githubusercontent.com/mwobs/Porto_Alegre_Flood_Mapping_Project/main/04_Documentation/Screenshots/Porto_Alegre_Flood_Exposure_Map.png)

### 7.2 Infrastructure Exposure Map

This final map highlights the spatial relationship between the mapped flood extent, exposed building features and road sections within the flood footprint.

![Porto Alegre Infrastructure Exposure Map](https://raw.githubusercontent.com/mwobs/Porto_Alegre_Flood_Mapping_Project/main/03_Maps_and_Exports/Porto_Alegre_Infrastructure_Exposure_Map.png)

**Download the final map exports:**

- [Download Infrastructure Exposure Map (PDF)](https://github.com/mwobs/Porto_Alegre_Flood_Mapping_Project/blob/main/03_Maps_and_Exports/Porto%20Alegre%20Infrastructure%20Exposure%20Map.pdf)
- [View Infrastructure Exposure Map (PNG)](https://github.com/mwobs/Porto_Alegre_Flood_Mapping_Project/blob/main/03_Maps_and_Exports/Porto_Alegre_Infrastructure_Exposure_Map.png)

## 8. Challenges and What I Learned

One challenge was handling overlapping flood polygons, which could inflate the calculated flooded area. I used the Dissolve operation to combine the overlapping polygons and calculate the unique mapped flood area.

Another challenge was measuring road exposure accurately. Selecting roads that intersected floodwater included their full feature lengths, so I applied the Clip operation to isolate the actual road sections within the flood extent before calculating their lengths.

This improved my understanding of spatial relationships, geoprocessing choices and the importance of selecting the correct analytical method for a GIS problem.

## Skills Demonstrated

- **QGIS project management:** Organised a multi-layer GIS project containing source data, intermediate processing outputs and final map exports.
- **Raster data processing:** Worked with a 30-metre NASA OPERA DSWx-HLS satellite-derived flood raster.
- **Vector data processing:** Prepared and analysed municipal boundaries, building footprints and road network datasets.
- **Geoprocessing:** Applied Clip, Dissolve and Extract by Location operations to prepare and analyse spatial datasets.
- **Spatial analysis:** Assessed the spatial relationship between mapped flood extent and urban infrastructure.
- **Coordinate reference systems:** Worked with geographic and projected coordinate reference systems for spatial processing and measurement.
- **OpenStreetMap data handling:** Prepared building and road datasets for infrastructure exposure analysis.
- **Infrastructure exposure assessment:** Identified building features and road sections intersecting the mapped flood extent.
- **Area and length calculations:** Calculated unique flooded area, building exposure rates and road length within mapped floodwater.
- **Cartographic design:** Created professional print layouts and exported maps to communicate spatial findings.

## 10. Limitations

- **Exposure does not confirm damage:** The results identify spatial overlap between infrastructure and mapped floodwater. They do not establish building damage, flood depth, road closures or actual disruption.
- **Satellite observation period:** The flood mosaic represents mapped inundation conditions captured during 5–7 May 2024. It does not provide a complete chronology of the entire flooding event.
- **Satellite data limitations:** Optical satellite observations can be affected by cloud cover, vegetation and urban conditions. Some flooded areas may therefore be missed.
- **Building intersection method:** A building is counted as exposed if any part of its geometry intersects the mapped flood extent. This does not mean the entire building was flooded or damaged. The result also depends on the completeness and accuracy of the available building data.
- **OpenStreetMap data currency:** Building and road data reflect the state of OpenStreetMap when the datasets were downloaded and may be incomplete or out of date.
- **Road network classification:** The total road length depends on the road features included in the downloaded OpenStreetMap dataset. The analysis represents the available mapped road network rather than a verified inventory of every road in the municipality.
- **Repository scope:** Large source and intermediate GeoPackage files are retained locally and are not all included in the GitHub repository. The repository contains selected final outputs and supporting datasets. Reproducing the complete analysis requires obtaining the original source datasets and regenerating the intermediate outputs.

## 11. Potential Future Improvements

- Incorporate population data to estimate the number of people potentially exposed to flooding.
- Assess the exposure of critical facilities, including hospitals, schools and emergency services.
- Compare flood extent across multiple satellite observation dates to examine changes over time.
- Investigate the distribution of exposed buildings in relation to population density and land use.
- Incorporate additional flood-depth or ground-observation data to improve impact assessment.

## 12. Conclusion

This project demonstrates how open satellite-derived flood data and open geospatial infrastructure datasets can be combined to assess urban flood exposure using QGIS.

The analysis identified approximately 70.04 km² of mapped floodwater within Porto Alegre, representing 14.12% of the municipality. It also identified 3,861 building features intersecting the flood extent and approximately 26 km of road network within mapped floodwater.

Beyond producing flood maps, the project demonstrates the practical application of GIS workflows for spatial measurement, infrastructure exposure assessment and communicating geographical findings.

The results provide an example of how geospatial analysis can support disaster risk assessment, urban planning and infrastructure resilience, while recognising the limitations of satellite-derived flood information and open infrastructure data.

## References

1. Munasinghe, D., Handwerger, A., Frasson, R. P. M., Bonnema, M., Jones, J., Chan, S., Cohen, S., & Bekaert, D. (2026). *OPERA DSWx-HLS Flood Extent Mosaics for the 2024 Rio Grande do Sul Floods*. Zenodo. https://doi.org/10.5281/zenodo.21430962

2. NASA Jet Propulsion Laboratory. *OPERA Dynamic Surface Water Extent from Harmonized Landsat Sentinel-2 (DSWx-HLS).* https://www.jpl.nasa.gov/go/opera/products/

3. Instituto Brasileiro de Geografia e Estatística (IBGE). *Brazilian Municipal Geographic Data.* https://www.ibge.gov.br/

4. OpenStreetMap contributors. *OpenStreetMap.* https://www.openstreetmap.org/

---

*Developed using QGIS | GIS Portfolio Project*

*GitHub repository: [Porto Alegre Flood Mapping and Infrastructure Exposure Analysis](https://github.com/mwobs/Porto_Alegre_Flood_Mapping_Project)*
