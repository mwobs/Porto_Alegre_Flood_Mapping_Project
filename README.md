

\# Porto Alegre Flood Mapping and Infrastructure Exposure Analysis



\*\*Location:\*\* Porto Alegre, Rio Grande do Sul, Brazil  

\*\*Project type:\*\* Geographic Information Systems (GIS) and Spatial Analysis  

\*\*Software:\*\* QGIS  

\*\*Flood event:\*\* May 2024 Rio Grande do Sul Floods  

\*\*Primary focus:\*\* Flood extent mapping and infrastructure exposure assessment



\## 1. Project Overview



This project examines flood-affected areas in Porto Alegre, Rio Grande do Sul, Brazil, following the severe flooding that occurred in May 2024.



Using satellite-derived flood data and OpenStreetMap infrastructure data, the project identifies areas affected by floodwater and assesses the exposure of buildings and road networks.



The analysis was conducted in QGIS to demonstrate the application of geospatial data processing, spatial analysis, raster interpretation and cartographic visualisation.



\## 2. Project Objectives



\- Map flood-affected areas within Porto Alegre.

\- Visualise the spatial distribution of floodwater.

\- Identify buildings located within the mapped flood extent.

\- Assess road network exposure to floodwater.

\- Produce a final flood exposure map for visual interpretation.



\## 3. Study Area



The study area is Porto Alegre, the capital city of Rio Grande do Sul state in southern Brazil.



The city experienced significant flooding during the May 2024 disaster, making it a suitable area for examining the spatial relationship between flood extent and urban infrastructure.



\## 4. Data Sources



The project uses the following datasets:



| Dataset | Source | Purpose |

|---|---|---|

| Flood extent raster | NASA | Mapping floodwater |

| Buildings | OpenStreetMap | Building exposure assessment |

| Roads | OpenStreetMap | Road exposure assessment |

| Administrative and supporting data | Supporting project datasets | Study area and spatial reference |



\## 5. Methodology



The analysis was completed in QGIS through the following stages:



1\. \*\*Data preparation:\*\* Loaded and organised satellite flood data and OpenStreetMap datasets.

2\. \*\*Flood mapping:\*\* Used the flood raster to identify and visualise affected areas.

3\. \*\*Building assessment:\*\* Examined buildings in relation to the mapped flood extent.

4\. \*\*Road assessment:\*\* Analysed road networks in relation to flood-affected areas.

5\. \*\*Spatial processing:\*\* Prepared and refined the relevant spatial layers for the exposure assessment.

6\. \*\*Cartographic presentation:\*\* Designed the final flood exposure map.



\## 6. Key Outputs



The project produced the following spatial datasets and outputs:



\- Flood water polygons.

\- Porto Alegre building datasets.

\- Flood-exposed building datasets.

\- Porto Alegre road datasets.

\- Flood-exposed road datasets.

\- Final flood exposure map in PDF format.



\## 7. Map Preview



!\[Porto Alegre Flood Exposure Map](04\_Documentation/Screenshots/Porto\_Alegre\_Flood\_Exposure\_Map.png)



\*\*Final map:\*\* `03\_Maps\_and\_Exports/Porto Alegre Flood Exposure Map Final.pdf`



\## 8. Project Folder Structure



```text

Porto\_Alegre\_Flood\_Mapping\_Project/

│

├── 01\_QGIS\_Project/

│   └── Brazil\_Flood\_Infrastructure.qgz

│

├── 02\_Data/

│   ├── 01\_NASA\_Flood\_Data/

│   ├── 02\_OpenStreetMap\_Data/

│   ├── 03\_Building\_Data/

│   ├── 04\_Road\_Data/

│   └── 05\_Flood\_Analysis\_Outputs/

│

├── 03\_Maps\_and\_Exports/

│   └── Porto Alegre Flood Exposure Map Final.pdf

│

├── 04\_Documentation/

│   └── Screenshots/

│       └── Porto\_Alegre\_Flood\_Exposure\_Map.png

│

└── README.md

```



\## 9. Skills Demonstrated



\- QGIS and GIS project management

\- Raster data visualisation

\- Vector data processing

\- Spatial analysis

\- Flood extent mapping

\- Infrastructure exposure assessment

\- OpenStreetMap data handling

\- Cartographic design

\- Geospatial data organisation



\## 10. Limitations



This project provides a spatial exposure assessment based on the available flood and infrastructure datasets.



The mapped exposure should not be interpreted as verified building damage, actual flood depth, or confirmed road inaccessibility. Results depend on the accuracy, resolution and temporal coverage of the input datasets.



\## 11. Conclusion



This project demonstrates how GIS and satellite-derived flood information can be combined with open-source infrastructure data to examine potential exposure of urban buildings and road networks to flooding.



It highlights the value of geospatial analysis in disaster mapping, urban planning and risk assessment.



\---



\*\*Developed using QGIS | GIS Portfolio Project\*\*



