<!-- GitHub profile README | Bipul Roy | @Bipul-roy-AI -->

<p align="center">
  <img src="assets/cover.svg" width="100%" alt="Bipul Roy, computational geography and geospatial research cover banner">
</p>

<h1 align="center">Bipul Roy</h1>
<p align="center"><strong>Computational Geographer · GIS Analyst · Geospatial Researcher</strong></p>
<p align="center">Hydrodynamic Modelling · Earth Observation · Spatial Epidemiology · Environmental Data Science</p>
<p align="center">
  <a href="https://bipul-roy-ai.github.io/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/bipul-roy-635140171/">LinkedIn</a> ·
  <a href="mailto:bipulroyedu@gmail.com">Email</a>
</p>

---

## About

I'm a GIS analyst and geospatial researcher in Bangladesh. My work covers hydrodynamic flood modelling, satellite-based environmental monitoring, and the Python, QGIS and Google Earth Engine tools I build to make that work repeatable.

I work remotely as a GIS Analyst at SPEKTER GmbH (Germany), preparing data for coupled 1D/2D drainage and flood models. I'm also a Research Assistant at the Space and Environment Research Center (SERC), Bangladesh, where I study satellite methane monitoring over rice-growing landscapes. Before that I was a Research Consultant at CEGIS, mapping land use and land cover from high-resolution satellite and UAV imagery.

## Research interests

- Compound flooding: tidal-rainfall interaction, urban drainage, 1D/2D model coupling
- Remote sensing: SAR, Sentinel and Landsat time series, surface water, land-cover change
- Wetlands and ecohydrology: soil moisture, methane, flash-flood disturbance, water balance
- Environmental health: air pollution, urban heat, dengue and spatial epidemiology

## Research

Each study has a write-up on my [portfolio](https://bipul-roy-ai.github.io/#research) and, where a repository exists, the code and data. Most of the work is exploratory and not validated against field measurements. Every entry below says what its result cannot show.

### Wetlands and ecohydrology

| Study | Question and data | Selected result and limits |
| :--- | :--- | :--- |
| **Hakaluki Haor: wetland change, rainfall and methane**<br>[Study](https://bipul-roy-ai.github.io/#study-hakaluki) · [Code](https://github.com/Bipul-roy-AI/Hakaluki-Haor-Wetland-Methane-Research) | Does the radar signal over a large seasonal wetland follow the monsoon, does rainfall explain the differences between years, and can satellites say anything useful about methane? Sentinel-1 and 2, CHIRPS, ERA5-Land and TROPOMI methane for 2019-2025, plus an ESA Biomass P-band pilot from October 2026. | Low-backscatter area follows the monsoon. The May 2022 and June 2023 transitions are similar and large, and June 2024 is very sensitive to the threshold. With each year held out, a rainfall and temperature Ridge model had a lower RMSE than a month-median baseline (17.45 against 19.15 km²) but a higher MAE (13.65 against 13.26 km²). TROPOMI methane has values in 69 of 84 months and is missing in many monsoon months. These are radar observations, not validated flood extents or emission estimates. |
| **Haor Flood Assessment**<br>[Study](https://bipul-roy-ai.github.io/#study-haorflood) | Did the June 2022 flood change the ecological condition of Hakaluki and Tanguar Haors, or only their water cover? RSEI and water-benefit indices on a 500 m grid, compared with same-season composites for 2019-2024. | Index changes largely followed water cover (water share 0.27 to 0.98 in Hakaluki and 0.79 to 0.93 in Tanguar). There is no clear evidence that the flood changed ecological condition. Not peer reviewed or field validated. |
| **Chittagong Hill Tracts: soil-moisture gap filling**<br>[Study](https://bipul-roy-ai.github.io/#study-cht) · [Code](https://github.com/Bipul-roy-AI/cht-soil-moisture-gapfilling) | Can SMAP soil moisture be reconstructed where retrievals fail quality screening, using Sentinel-1 radar, vegetation and rainfall? Bandarban, Khagrachhari and Rangamati, 2019-2022. | Only 7.11% of 248,400 sampled SMAP records passed screening. On held-out 2022 records, XGBoost reached RMSE 0.0555 m³/m³ against 0.0701 for a calendar-month baseline (about 20.8% lower). The reference is the SMAP product, not field measurements. |
| **Bangladesh crop phenology**<br>[Code](https://github.com/Bipul-roy-AI/bangladesh-crop-phenology) | Can candidate vegetation growth cycles be detected from Earth Engine time series, and how well do they agree with the AgriclimateBD crop-calendar data? | Research prototype. The first Earth Engine export (Barguna, 2025 radar) has been processed, and the repository documents its coverage limits. |

### Urban environment, heat and health

| Study | Question and data | Selected result and limits |
| :--- | :--- | :--- |
| **Urban Forestry GeoAI: native street trees in Mott Haven, South Bronx**<br>[Study](https://bipul-roy-ai.github.io/#study-urban-forestry) · [Interactive 3D planner](https://bipul-roy-ai.github.io/urban-forestry/) · [Code](https://github.com/Bipul-roy-AI/Urban-Forestry-GEOAI) | Which 20 trees should a planner plant first: those on the hottest sidewalks, or those that add the most shade? A 0.478 km² pilot with a 1 m grid, LiDAR surfaces, SOLWEIG radiant temperature, a native-species screen and a 97-site plan. | Across 50 sun positions from 15 May to 15 September 2025, the shade-first plan added a mean 386.9 m² of shaded sidewalk against 253.3 m² for the heat-first plan, and was ahead at 48 of 50 positions. Modelled only: not validated against field measurements, and the 2014 LiDAR surface and assumed crown sizes are the main limits. Revised in November 2026 after an external audit. |
| **Chattogram Urban EcoScore**<br>[Study](https://bipul-roy-ai.github.io/#study-uesi) | How does ecological quality vary across a coastal port city? A six-indicator index (human disturbance, resistant surface, proximity, building effect, a modified remote-sensing ecological index and species richness) with PCA weights, for Chattogram City Corporation in 2025. | 49.8% of the city is rated Poor or Fair. The mean score is 0.34 in industrial areas and 0.89 in forest, and scores are strongly clustered in space (global Moran's I 0.83). Not field validated. |
| **Dhaka air quality**<br>[Study](https://bipul-roy-ai.github.io/#study-dhaka) · [Code](https://github.com/Bipul-roy-AI/Dhaka-Air-Quality-Climate-Research) | How do PM₂.₅, weather and atmospheric conditions vary by season in Dhaka? Observed U.S. Embassy PM₂.₅ (2016-2021), NASA POWER meteorology and a credited reproduction of the HyAQMet regional data (2017-2022). | Winter mean PM₂.₅ is 172.02 µg/m³ against 33.53 in the monsoon. The short-period trend is uncertain. Regional CAMS values track the monitor (r = 0.897 over 1,752 days) with a bias of +16.15 µg/m³. |
| **ShasthoPath: healthcare access in Bangladesh**<br>[Study](https://bipul-roy-ai.github.io/#study-shasthopath) · [Live map](https://bipul-roy-ai.github.io/Health_care_accessibility/) · [Code](https://github.com/Bipul-roy-AI/Health_care_accessibility) | How far are people from care, and how does flooding change that? 39,442 DGHS facility records linked to the 2022 census on a 1 km grid, with travel time, inequality, spatial clusters and satellite flood maps for 2000-2025. The map is in English and Bangla. | Median travel time is 7.2 minutes to any hospital but 49.6 to a blood bank. In the June to August 2020 flood scenario, 8.4 million people lose a hospital within 60 minutes. This is a stress test, not a count of people cut off. |

## Manuscripts

- Saha, G., Rafi, & Roy, B. (2025). Decades of transformation: Quantifying the effects of urbanisation on the hydroclimate of Dhaka, Bangladesh. Manuscript under review.

## Methods and software

### Hydraulic modelling tools

ArcMap 10.8 toolboxes for preparing, checking and coupling drainage and flood model inputs.

| Tool | What it does |
| :--- | :--- |
| [MIKE model cross-check](https://github.com/Bipul-roy-AI/DHI_MIKE_m11-mu-m21fm-crosscheck) | Compares pipe and node shapefiles with MIKE 11, MIKE+ and MIKE 21 FM files and writes CSV reports of differing and missing values. Includes batch checking across several M21FM files. |
| [Mike Flood Setup](https://github.com/Bipul-roy-AI/Mike_Flood_Setup) | Writes the `.couple` file for a MIKE FLOOD Classic 2022 model, linking a MIKE 21 FM surface model to a MIKE 11 river model and/or a MIKE+ urban model. Does not change the input shapefiles or model files. |
| [Pipe and culvert mesh tool](https://github.com/Bipul-roy-AI/Pipe-Culvert-Mesh-Tool) | Fills pipe and culvert inflow and outflow levels from mesh polygon elevations. |
| [MU node attribute updater](https://github.com/Bipul-roy-AI/Mike-urban-network-node-updater) | Fills MU node attributes from pipe connectivity, optional DWG survey levels and mesh bathymetry. Backs up the shapefile before editing. |
| [DHI MIKE mesh cleaning](https://github.com/Bipul-roy-AI/DHI-MIKE-mesh-cleaning) | Cleans a MIKE 21 FM mesh at culvert ends, updates the culvert extent lines in the `.m21fm` file and grades the channel bed so water runs downstream. First version: on one manually cleaned test model (119 culverts) it matched the manual result at both ends of about half the culverts, so the CSV report needs review. |
| [Update Surveyed Pipes](https://github.com/Bipul-roy-AI/Update-Surveyed-Pipes) | Fills `Z_Inflow`, `Z_Outflow` and `Dia_mm` on digitized pipe and culvert lines by matching their end points to surveyed points and CAD points. Writes to the shapefile in place, so back it up first. |

### Geospatial software

| Tool | What it does |
| :--- | :--- |
| [Field Atlas](https://github.com/Bipul-roy-AI/georesearch-intelligence) | Free dashboard ([open it](https://bipul-roy-ai.github.io/georesearch-intelligence/)) for searching and tracking journal literature across GIS, remote sensing, geography, atmospheric science, public health and GeoAI. Searches 50 sources, including Crossref, OpenAlex and PubMed, with a daily paper feed, journal catalogue, topic classification and RIS export. |
| [Universal Satellite](https://github.com/Bipul-roy-AI/Universal-Satellite) | Searches 30 satellite and environmental data sources, downloads assets and computes spectral indices (280 formulas) from QGIS, ArcGIS Pro, Python or Node/TypeScript. |
| [Earth Engine Research Workbench](https://github.com/Bipul-roy-AI/gee_interactive_downloader) | Local Streamlit app that exports GeoTIFFs, CSV time series and JSON method records, with scene IDs and processing settings kept alongside the data. |
| [Sentinel Data Toolbox for QGIS](https://github.com/Bipul-roy-AI/qgis-sentinel-toolbox) | QGIS plugin for searching, downloading and preprocessing Sentinel-1 and Sentinel-2 imagery, using Planetary Computer or Copernicus Data Space. |
| [Watershed Rainfall Analyzer](https://github.com/Bipul-roy-AI/watershed-rainfall-analysis) | Area-weighted basin rainfall statistics with Mann-Kendall, Sen's slope, Pettitt and SPI. Ships with Docker and a citation file. |
| [Land surface temperature mapping](https://github.com/Bipul-roy-AI/Automated-Land-Surface-Temperature-LST-Mapping) | Command-line LST retrieval from Landsat 8/9, MODIS, ECOSTRESS and ASTER, with tests. Downscaling and trend functions are experimental. |
| [Bangladesh Waterbody Health Index](https://github.com/Bipul-roy-AI/Bangladesh-Waterbody-Health-Index) | Earth Engine app script that scores waterbodies from 0 to 100 using dry-season water spread, persistence, rainfall adequacy and catchment condition. An independent reimplementation of a publicly described index, not validated against field data, so a screening aid only. |
| [Surface water analysis](https://github.com/Bipul-roy-AI/Bangladesh-surface-water-analysis) | Earth Engine monsoon and dry-season surface water extent for Bangladesh, with a mangrove NDVI filter. |
| [Water balance and recharge](https://github.com/Bipul-roy-AI/gee-water-balance-recharge-bangladesh) | Screening-level groundwater recharge for Bangladesh in 2022 from IMERG, MODIS ET and GLDAS. |
| [LULC classification engine](https://github.com/Bipul-roy-AI/gee-lulc-research-engine) | Earth Engine land-cover classification with Random Forest, SVM and CART and server-side K-fold validation. |
| [Bangladesh GEE Analysis](https://github.com/Bipul-roy-AI/GEE_Analysis) | Bangladesh adaptations of 245 Earth Engine tutorial files in 15 themes, plus a Python toolkit with 16 national workflows and a sequential export runner. Not yet run against Earth Engine, so outputs are unverified. |
| [Topographic soil-moisture controls](https://github.com/Bipul-roy-AI/topographic-soil-moisture-controls) | Spatial cross-validation demo on a synthetic soil-moisture target. |

## Experience

| Role | Organization | Focus |
| :--- | :--- | :--- |
| GIS Analyst, Jul 2025 to present | SPEKTER GmbH, Germany (remote) | Coupled 1D/2D hydrodynamic models, municipal drainage and infrastructure mapping |
| Research Assistant, Feb 2025 to present | Space and Environment Research Center (SERC) | Satellite and SAR analysis for rice-field methane research |
| Research Consultant, May 2024 to Jul 2025 | CEGIS, Bangladesh | Satellite and UAV land-cover mapping, ISO LCCS workflows |
| Field Researcher, Feb to Mar 2024 | Shahjalal University of Science & Technology | Air, noise and water-quality assessment at Kuakata Sea Beach |

## Education

- Graduate studies in GIS for Environment and Development, Jahangirnagar University, Bangladesh. Thesis on compound tidal-rainfall flooding in Chattogram's khal system.
- BSc in Geography and Environment, Shahjalal University of Science & Technology, Bangladesh (2024). Thesis on dengue spatial epidemiology in Chattogram.

## Tools

- GIS and Earth observation: ArcGIS Pro, ArcMap, QGIS, Google Earth Engine, Sentinel-1/2, ERDAS IMAGINE, UAV mapping
- Hydraulic modelling: MIKE+, MIKE 11, MIKE 21 FM, MIKE FLOOD, HEC-RAS, Hydro_AS, SMS, EPANET, Civil 3D
- Programming and statistics: Python (pandas, NumPy, GeoPandas, scikit-learn, XGBoost), JavaScript, SQL, R, SPSS

## Community

- GIS instructor at School of Research, teaching spatial analysis and map visualisation
- Rapid flood mapping and vulnerability assessment during the 2024 Feni-Cumilla floods

## Contact

I'm open to collaboration on hydrodynamic modelling, environmental remote sensing, geospatial automation and spatial epidemiology.

[Email](mailto:bipulroyedu@gmail.com) · [LinkedIn](https://www.linkedin.com/in/bipul-roy-635140171/) · [Portfolio](https://bipul-roy-ai.github.io/)
