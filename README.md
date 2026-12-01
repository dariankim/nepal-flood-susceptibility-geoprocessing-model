# Automated Geoproessing Model for Multi-Scale Flood Susceptibility Based on Nepal Data
This repository contains the pipeline for a geoprocesing model and QGIS template for flood susceptibility used on Nepal. Three map scales are produced based on the regions of Nepal, Bagmati Province, and the 2026 Nepal-Tibet flash flood damage extent. Data is processed using weighted linear combination formula based on elevation, slope, and total accumulated rainfall. Final map images are normalized for relative scale comparison between the different regions. The geoprocessing model pipeline can be used for different regions if provided the correct raster and vector file for the region. More information will be discussed in the "Reproducing the Analysis" section. 

<p align="center">
    <img src="https://raw.githubusercontent.com/dariankim/nepal-flood-susceptibility-geoprocessing-model/main/images/Nepal Flood Susceptibility.png">
</p>
<p align="center"><em> Shows the flood susceptibility in Nepal. Brighter colors indicates higher susceptibility.</em></p>
<p align="center">
    <img src="https://raw.githubusercontent.com/dariankim/nepal-flood-susceptibility-geoprocessing-model/main/images/Bagmati Province Flood Susceptibility.png">
</p>
<p align="center"><em> Shows the flood susceptibility in Bagmati Province, Nepal. Brighter colors indicates higher susceptibility.</em></p>
<p align="center">
    <img src="https://raw.githubusercontent.com/dariankim/nepal-flood-susceptibility-geoprocessing-model/main/images/2026 Nepal-Tibet Flood Susceptibility.png">
</p>
<p align="center"><em> Shows the flood susceptibility based on the damage extent of the 2026 Nepal-Tibet flood. Brighter colors indicates higher susceptibility.</em></p>
<p align="center">
    <img src="https://raw.githubusercontent.com/dariankim/nepal-flood-susceptibility-geoprocessing-model/main/images/Geoprocessing Model Pipeline.png">
</p>
<p align="center"><em> Shows the geoprocessing model pipeline used in this analysis. </em></p>

## Key Takeaway
* **High Mountain Flood Susceptibility:** The geoprocessing model is able to identify flood susceptibility across Nepal's northern Himalayan region. Theses areas acts as primary drivers for high-velocity floods and debris flows that settle in Nepal's southern region.
* **Geoprocessing Model for Floods:** Through weighted linear combination using elevation, slope, and the total accumulated rainfall, this geoprocessing model is able to identify areas that are susceptible to floods. Spatial analysis through data processing from the geoprocessing model locates spatial trends associated with overall flood susceptibility. Can also be used in multi-scale spatial analysis, but must be normalized for direct comparison.

## Reproducing the Analysis
To run the geoproessing model, the model requires the region of interest vector file, elevation raster file, and accumulative rainfall raster file. Inside the geoproessing model, the user must make sure the file CRS are the same. Reproject layer block can be added to process the raster files and convert the CRS as well. The user must then take into account any NoData values in the raster layers. Lastly, the user should run the geoprocessing model, assign the required files, and fix raster format issues in the Rainfall Reprojection "Additional command-line parameters" target size the model indicates with command line -ts width# height#. The user then runs again for the final processed flood susceptibility raster layer. The QGIS template and geoprocessing model are available in the repository under the .qgz file and the model3 file. Information about the target size is shown below. 

<p align="center">
    <img src="https://raw.githubusercontent.com/dariankim/nepal-flood-susceptibility-geoprocessing-model/main/images/Raster Format Fix.png">
</p>
<p align="center"><em> In the Rainfall Reprojection block click "Show advanced parameters", then scrolls down to "Additional command-line parameters." Inside this, you will find -ts width# height#. Replace the line width# and height# indicated in the initial geoprocessing model run error to reformat and align the raster files. (Ex: width and height to be added is 1422 815)</em></p>

Note: The Nepal.tif and Nepal Normalized.tif layers in QGIS are not availible in the repsoitory. These are files not needed for the geoprocessing model as they are the result of the finished product and normalized, but are too large to fit into the GitHub repository without breaking the .tif layers. 

## Limitations
* **Weighted Linear Combination Constraints:** Algorithm used for the weighted linear combination formula only creates a general relationship, thus weights and formula are subjective. Flood triggers are non-linear and can be bias towards certain terrains.
* **Algorithm Format Conflicts:** Due to the bilinear algorithm used to reformat the accumulative rainfall raster file, the borders are prone to data edge distortions. This is seen when overlapping the processed normalized raster layers together.
* **Spatial Resolution:** Both raster files have different spatial resolution which can distort the final processed data due to reformatting and aligning the files together. The algorithm used, will introduce noise.
* **Temporal Resolution:** Data from raster files align in different time intervals based on multi-year data collection and historical totals. Nepal flood susceptibility can only be generalized. 

## References
1. Kiran Joshi, Era Shrestha & Family, "SHAPE FILES OF NEPAL DOWNLOAD", [maze.com.np](https://www.maze.com.np/maps/Nepal-Shp) 
2. United Nations Satellite Centre (UNOSAT), "Satellite-Detected Newly Formed Barrier Lakes Following an Ice-Rock Avalanche in Rasuwa District, Nepal, as of 28 August 2026", [data.humdata.org](https://data.humdata.org/en/dataset/newly-formed-barrier-lakes-following-an-ice-rock-avalanche-in-rasuwa-district-nepal-as-of-)
3. The Humanitarian Data Exchange (HDX), “Nepal Digital Model Elevation (DEM)”, [data.humdata.org](https://data.humdata.org/dataset/nepal-digital-model-elevation-dem)
4. Climate Hazards Center, UC Santa Barbara, “CHIRPS: Rainfall Estimates from Rain Gauge and Satellite Observations”, [chc.ucsb.edu](https://www.chc.ucsb.edu/data/chirps3)
5. Climate Hazards Center, UC Santa Barbara, "Index of /products/CHIRPS/v3.0/annual/global/tifs/", [data.chc.ucsb.edu](https://data.chc.ucsb.edu/products/CHIRPS/v3.0/annual/global/tifs/)
