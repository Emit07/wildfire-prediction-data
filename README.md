# California Wildfire Risk Prediction Data

This repository hosts the data used for training and testing a machine learning (XGBoost) model to predict the risk of wildfires in California and how that risk will shift with climate change.

[Link to wildfire risk prediction model](https://github.com/Emit07/wildfire-prediction)

## Using data for model

To use this data with the model, first clone this repo onto your machine.

```bash
git clone https://github.com/Emit07/wildfire-prediction-data
```

If you are running the model via colab notebooks you have to upload this data to your drive. The default path to this data is in `wildfire_project/data/` or if you are looking at the Google Drive path `/content/drives/MyDrive/wildfire_project/data`. You are welcome to change this path in the notebooks, upload the files directly to colab, or run the model on your machine.

## Data Sources

The dataset we used to train and test the model is standardized work compiled from multiple public sources. The original data has been modified, filtered, and applied for machine learning purposes.

| Source | Data | Citation |
|---|---|---|
| CAL FIRE FRAP | Historical fire perimeters | Contains data from the California Department of Forestry and Fire Protection (CAL FIRE) Fire and Resource Assessment Program (FRAP), modified by the author. |
| Copernicus ERA5 | Temperature, precipitation, wind speed, soil moisture, solar radiation | Contains modified Copernicus Climate Change Service information (ERA5 Reanalysis). |
| MODIS + Google Earth Engine | Monthly NDVI (vegetation index) | MODIS NDVI data courtesy of the NASA Land Processes Distributed Active Archive Center (LP DAAC), retrieved and processed using Google Earth Engine. |
| USGS 3DEP | Elevation, slope, aspect (30m DEM) | Map services and data available from U.S. Geological Survey, National Geospatial Program. |

### Data Pipeline

All four sources were standardized to a **0.05° spatial grid (~5.6 km cells) with monthly time steps** and saved as CSV files:

- **Fire perimeters:** CAL FIRE FRAP shapefiles were rasterized to the grid. Each cell has a binary fire indicator for the month and, if ignited, the burned area in acres.
- **Weather:** ERA5 NetCDF files were regridded to the same spatial/temporal resolution.
- **Topography:** 30m DEM tiles were scraped from the USGS 3DEP online file system and aggregated to the grid (monthly variance was assumed to be negligible so we excluded the monthly time steps).
- **NDVI:** MODIS data was aggregated via Google Earth Engine to the same grid and monthly time steps.

The result is 4 clean CSV files with ~6 million rows (grid_id × year_month), ready for ML training.

## License & Data Attribution

Please cite the original data providers if you use this work:

- **CAL FIRE FRAP:** Contains data from the California Department of Forestry and Fire Protection (CAL FIRE) Fire and Resource Assessment Program (FRAP), modified by the author.
- **Copernicus ERA5:** Contains modified Copernicus Climate Change Service information (ERA5 Reanalysis).
- **MODIS/GEE:** MODIS NDVI data courtesy of the NASA Land Processes Distributed Active Archive Center (LP DAAC), retrieved and processed using Google Earth Engine.
- **USGS 3DEP:** Map services and data available from U.S. Geological Survey, National Geospatial Program.

