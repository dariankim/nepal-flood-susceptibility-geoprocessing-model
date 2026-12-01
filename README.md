# Automated Geoproessing Model for Multi-Scale Flood Susceptibility Based on Nepal Data
This repository contains the pipeline for a geoprocesing model and QGIS template for flood susceptibility used on Nepal. Three map scales are produced based on the regions of Nepal, Bagmati Province, and the 2026 Nepal-Tibet flash flood damage extent. Data is processed using weighted linear combination formula based on elevation, slope, and total rainfall. Final map images are normalized for relative scale comparison between the different regions. The geoprocessing model pipeline can be used for different regions if provided the correct raster and vector file for the region. More information will be discussed in the "Reproducing the Analysis" section. 

<p align="center">
    <img src="https://raw.githubusercontent.com/dariankim/nepal-flood-susceptibility-geoprocessing-model/main/images/Nepal Flood Susceptibility.png">
</p>
<p align="center"><em> Shows the flood susceptibility in Nepal. Brighter color indicates higher susceptibility.</em></p>
<p align="center">
    <img src="https://raw.githubusercontent.com/dariankim/nepal-flood-susceptibility-geoprocessing-model/main/images/Bagmati Province Flood Susceptibility.png">
</p>
<p align="center"><em> Shows the flood susceptibility in Bagmati Province, Nepal. Brighter color indicates higher susceptibility.</em></p>
<p align="center">
    <img src="https://raw.githubusercontent.com/dariankim/nepal-flood-susceptibility-geoprocessing-model/main/images/2026 Nepal-Tibet Flood Susceptibility.png">
</p>
<p align="center"><em> Shows the flood susceptibility based on the damage extent of the 2026 Nepal-Tibet flood. Brighter color indicates higher susceptibility.</em></p>
<p align="center">
    <img src="https://raw.githubusercontent.com/dariankim/nepal-flood-susceptibility-geoprocessing-model/main/images/Geoprocessing Model Pipeline.png">
</p>
<p align="center"><em> Shows the geoprocessing model pipeline used in this analysis. </em></p>

## Key Takeaway
From the data flood susceptibility is more prone in the northern areas of Nepal.

## Reproducing the Analysis


## Limitations


## References
1. Earth Observation Group, Payne Institute for Public Policy, Colorado School of Mines, "VIIRS Nighttime Day/Night Band Composites Version 1", [developers.google.com](https://developers.google.com/earth-engine/datasets/catalog/NOAA_VIIRS_DNB_MONTHLY_V1_VCMCFG#description) 
2. Earth Observation Group, Payne Institute for Public Policy, Colorado School of Mines, "VIIRS Nighttime Light", [eogdata.mines.edu](https://eogdata.mines.edu/products/vnl/)
3. OpenStreetMap contributors, “Relation: Phnom Penh (2199033)”, [openstreetmap.org](https://www.openstreetmap.org/relation/2199033)
4. OpenStreetMap contributors, “Relation: Kandal (2200251)”, [openstreetmap.org](https://www.openstreetmap.org/relation/2200251)
