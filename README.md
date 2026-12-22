<div align="center">

# 🌍 Awesome Climate & Agriculture [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Open data, tools and courses for people who build software for the field: climate, soil, water, crops and satellites.**

With a section for Mexico 🇲🇽 · [Suggest a resource](CONTRIBUTING.md)

</div>

> [!TIP]
> **New here?** Get weather from NASA POWER, soil from SoilGrids and imagery from Copernicus Data Space, then open everything in QGIS. All four are free.

Contributions welcome! Read the [contributing guidelines](CONTRIBUTING.md) first.

---

## Contents

- [Climate Data](#climate-data)
- [Soil Data](#soil-data)
- [Remote Sensing](#remote-sensing)
- [Evapotranspiration & Irrigation](#evapotranspiration--irrigation)
- [Vegetation Indices](#vegetation-indices)
- [Crop Modeling](#crop-modeling)
- [Machine Learning for Agriculture](#machine-learning-for-agriculture)
- [Mexico Specific](#mexico-specific)
- [Communities & Conferences](#communities--conferences)
- [Learning](#learning)

---

## Climate Data

- [NASA POWER](https://power.larc.nasa.gov/) — Solar radiation, meteorological and climate data API for renewable energy and agroclimatology.
- [Copernicus Climate Data Store (ERA5)](https://cds.climate.copernicus.eu/) — Access to ERA5 reanalysis and hundreds of climate datasets from the Copernicus programme.
- [OpenWeather API](https://openweathermap.org/api) — Current, forecast, and historical weather data for any location.
- [World Bank Climate Knowledge Portal](https://climateknowledgeportal.worldbank.org/) — Climate data, vulnerability assessments, and adaptation tools by country.
- [CHIRPS Rainfall Data](https://www.chc.ucsb.edu/data/chirps3) — High-resolution quasi-global rainfall estimates (1981–present) from UCSB Climate Hazards Center.

## Soil Data

- [SoilGrids (ISRIC)](https://soilgrids.org/) — Global gridded soil information at 250m resolution (properties, classes, uncertainty).
- [FAO Soils Portal](https://www.fao.org/soils-portal/en/) — Global soil information hub with maps, databases, and the Harmonized World Soil Database.
- [OpenLandMap](https://openlandmap.org/) — Open portal to global environmental data including soil, climate, vegetation, and terrain layers.

## Remote Sensing

- [Google Earth Engine](https://earthengine.google.com/) — Planetary-scale geospatial analysis platform with a multi-petabyte data catalog.
- [Sentinel Hub](https://www.sentinel-hub.com/) — Cloud API for satellite imagery processing. Includes [EO Browser](https://apps.sentinel-hub.com/eo-browser/).
- [Copernicus Data Space](https://dataspace.copernicus.eu/) — Free Sentinel satellite data access (successor to the old Copernicus Open Access Hub).
- [MODIS Data (NASA)](https://modis.gsfc.nasa.gov/data/) — Moderate Resolution Imaging Spectroradiometer data portal.
- [Landsat (USGS)](https://www.usgs.gov/landsat-missions) — Landsat satellite imagery. Data available via [EarthExplorer](https://earthexplorer.usgs.gov/).
- [QGIS](https://qgis.org/) — Free, open-source cross-platform geographic information system.
- [OpenDroneMap](https://github.com/OpenDroneMap/ODM) — Turns drone photos into orthomosaics, elevation models and point clouds.
- [Rasterio](https://github.com/rasterio/rasterio) — Python library for reading and writing geospatial raster datasets.
- [GeoPandas](https://geopandas.org/) — Python library extending pandas for spatial operations on geometric types.

## Evapotranspiration & Irrigation

- [OpenET](https://etdata.org/) — Satellite-based evapotranspiration data platform using an ensemble of six ET models.
- [PyETo](https://github.com/woodcrafty/PyETo) — Python package for calculating reference/potential evapotranspiration (FAO-56, Hargreaves, Thornthwaite).
- [RefET](https://github.com/WSWUP/RefET) — ASCE Standardized Reference Evapotranspiration Functions in Python.
- [FAO-56](https://www.fao.org/4/x0490e/x0490e00.htm) — Full text of the reference guide for computing crop water requirements.
- [pyfao56](https://github.com/kthorp/pyfao56) — Python implementation of the FAO-56 dual crop coefficient method.
- [riego-calc](https://github.com/reliasdomi/riego-calc) — Browser calculator of ET₀ and irrigation schedules for 20 Mexican crops (Spanish).
- [FAO AQUASTAT](https://www.fao.org/aquastat/en/) — Global information system on water resources, water use, and agricultural water management.
- [AquaCrop (FAO)](https://www.fao.org/aquacrop/en/) — Crop water productivity model simulating yield response to water.

## Vegetation Indices

- [Awesome GEE Community Catalog](https://gee-community-catalog.org/) — Community-sourced geospatial datasets curated for Google Earth Engine. [GitHub](https://github.com/samapriya/awesome-gee-community-datasets).
- [Ndvi2Gif](https://github.com/Digdgeo/Ndvi2Gif) — Python library for creating multi-seasonal remote sensing index composites via GEE.
- [kNDVI](https://github.com/IPL-UV/kNDVI) — Kernel NDVI implementation in Python, JavaScript (GEE), R, Julia, and MATLAB.
- [sentinelsat](https://github.com/sentinelsat/sentinelsat) — Python API and CLI to search and download Copernicus Sentinel satellite images.
- [NDVI on GitHub](https://github.com/topics/ndvi) — Collection of NDVI-related repositories.

## Crop Modeling

- [DSSAT](https://dssat.net/) — Decision Support System for Agrotechnology Transfer; dynamic crop growth simulation for 45+ crops.
- [APSIM](https://www.apsim.info/) — Agricultural Production Systems Simulator with 80+ modules for plant, animal, soil, and climate interactions.
- [CropSyst](https://modeling.bsyse.wsu.edu/CS_Suite/cropsyst/) — Multi-year, multi-crop daily time step growth simulation model (Washington State University).

## Machine Learning for Agriculture

- [AgML](https://github.com/Project-AgML/AgML) — Centralized framework for agricultural ML with public datasets, benchmarks, and pretrained models.
- [PlantVillage Dataset](https://github.com/spMohanty/PlantVillage-Dataset) — 54,306 images of healthy and diseased plant leaves. Also on [Kaggle](https://www.kaggle.com/datasets/emmarex/plantdisease).
- [Radiant Earth](https://radiant.earth/) — Open geospatial ML data and standards organization.
- [TensorFlow PlantVillage](https://www.tensorflow.org/datasets/catalog/plant_village) — PlantVillage dataset accessible via TensorFlow Datasets.

## Mexico Specific

- [CONAGUA / SMN](https://smn.conagua.gob.mx/es/) — Servicio Meteorologico Nacional: datos climatologicos, pronosticos y monitor de sequia.
- [SIAP](https://www.gob.mx/siap) — Servicio de Informacion Agroalimentaria y Pesquera; estadisticas oficiales agropecuarias de Mexico.
- [INIFAP](https://www.gob.mx/inifap) — Instituto Nacional de Investigaciones Forestales, Agricolas y Pecuarias.
- [CONABIO](https://www.gob.mx/conabio) — Comision Nacional para el Conocimiento y Uso de la Biodiversidad. Portal: [biodiversidad.gob.mx](https://www.biodiversidad.gob.mx/).
- [INEGI](https://www.inegi.org.mx/) — Instituto Nacional de Estadistica y Geografia; incluye [datos de suelo](https://en.www.inegi.org.mx/temas/suelo/).
- [Datos Abiertos Mexico](https://www.datos.gob.mx/) — Plataforma Nacional de Datos Abiertos del Gobierno de Mexico.

## Communities & Conferences

- [FOSS4G](https://foss4g.org/) — Free and Open Source Software for Geospatial international conference series (OSGeo).
- [NASA Harvest](https://www.nasaharvest.org/) — NASA's global consortium on food security and agriculture using Earth observations.
- [Open Agriculture Foundation](https://github.com/OpenAgricultureFoundation) — 51 repositories of open-source agricultural hardware and software.

## Learning

- [FAO eLearning Academy](https://elearning.fao.org/) — 700+ free multilingual courses on agriculture, food security, and climate-smart agriculture.
- [Google Earth Engine Tutorials](https://developers.google.com/earth-engine/tutorials/tutorials) — Official tutorials, guides, and trainings for GEE.
- [Awesome GEE](https://github.com/opengeos/Awesome-GEE) — Curated list of GEE resources, tutorials, and tools.
- [Spatial Thoughts: End-to-End GEE](https://courses.spatialthoughts.com/end-to-end-gee.html) — Comprehensive free course on Google Earth Engine.
- [Drones + IA para agricultura de precisión](https://github.com/reliasdomi/drones-ia-agro-es) — Hands-on course in Spanish with executed notebooks and public data.
- [Coursera: Agriculture, Economics and Nature](https://www.coursera.org/learn/agriculture-economics-nature) — Agricultural and environmental economics (University of Western Australia).
- [Coursera: Climate Change Mitigation](https://www.coursera.org/learn/climate-change-mitigation-and-adaptation) — Energy, transport, agriculture and land use in climate mitigation.

---

## Contributing

Contributions welcome! Please read the [contributing guidelines](CONTRIBUTING.md) before submitting a PR.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, [reliasdomi](https://github.com/reliasdomi) has waived all copyright and related or neighboring rights to this work.
