# ENSC36100FinalProject
This repository outlines the products of my final project.

### Intro
The purpose of this project is to create a composite map of ideal locations for enhanced rock weathering in the continental United States. This is completed by analyzing several criteria to identify areas of the country where multiple criteria overlap. To do so, it is necessary to gather geospatial data from several sources and filter them for the ideal conditions.

### Necessary Data
Soil pH Data: https://www.sciencebase.gov/catalog/item/5c1296b5e4b034bf6a85ea18 -- Download the STATSGO2_pH.zip and extract it to the proper folder.

Land Use Cover Data: https://www.mrlc.gov/data -- Download the 2025 Land Use (CONUS) data.

Temperature Data: https://cds.climate.copernicus.eu/datasets/sis-agrometeorological-indicators-timeseries?tab=download -- Download the "2m temperature 24 hour mean" data for the continental United States for every day of 2025 (1/1/25 - 12/31-25) as NetCDF files.

Precipitation Data: https://cds.climate.copernicus.eu/datasets/sis-agrometeorological-indicators-timeseries?tab=download -- Download the "Precipitation flux" data for the continental United States for every day of 2025 (1/1/25 - 12/31-25) as NetCDF files.

Mine Data: https://mrdata.usgs.gov/mrds/ -- Download the mrds-csv.zip file and extract to the proper folder.

Geochemical Composition Data: https://www.sciencebase.gov/catalog/item/623a26e4d34e915b67cdf5f4 -- Download the Geology_H3Grid_CONUS.zip and extract to the proper folder.

### Notebooks
soilph: This notebook will use rasterio to analyze the soil pH data.

land use: This notebook will use rasterio to analyze the land cover data.

temps and precips: This notebook will use a pcolormesh to analyze both the temperature and precipitation data.

mines: This notebook will analyze the mine location csv and add a buffer range.

geochem: This notebook will plot the locations of different rock types and identify our rock of interest (basalt).

### Order
The notebooks can be completed in any order, but the Composite notebook must be completed last.

### Required Python Packages
import os

import xarray as xr

import pandas as pd

import numpy as np

import matplotlib.pyplot as plt

import matplotlib as mpl

import cartopy.crs as ccrs

import cartopy.feature as cfeature

import geopandas as gpd

import rasterio

from rasterio.plot import show

from rasterio.plot import plotting_extent

from rasterio.features import shapes

from matplotlib.colors import ListedColormap, BoundaryNorm

from shapely import MultiPoint
