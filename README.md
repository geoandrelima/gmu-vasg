# Shoreline Transformational Adaptation: Forward Looking Nature Based Climate Resilience

Field data and analysis from a George Mason University project on how natural and nature-based features, such as salt marshes, oyster reefs and living shorelines, reduce wave energy along Virginia's coast.

The work was carried out with the [Mason Flood Hazards Research Lab](https://fhrl.pairsite.com/projects/) and funded through Virginia Sea Grant.

## Notebooks

| Notebook | Site |
| --- | --- |
| [`notebook_CRSA.ipynb`](notebook_CRSA.ipynb) | Captain Sinclair's Recreational Area |
| [`notebook_whittaker.ipynb`](notebook_whittaker.ipynb) | Whittaker Creek Canal |

GitHub does not display the interactive Plotly charts. To see them, run the notebooks or open the HTML versions on HydroShare. The saved copies of those charts were removed from `notebook_CRSA.ipynb` here to keep the file small enough to preview; its code and text are unchanged.

## Data

The data are too large for GitHub and are published on HydroShare under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/), along with the original notebooks and HTML versions. Both sites are in the Severn River area of Gloucester County, Virginia.

| Site | Contents | Size | DOI |
| --- | --- | --- | --- |
| Captain Sinclair's Recreational Area (2023-2024) | Wave time series (NetCDF), sensor locations (shapefile) | 1.5 GB | [10.4211/hs.060dd0ad11834a2793494c6914eaecf1](https://doi.org/10.4211/hs.060dd0ad11834a2793494c6914eaecf1) |
| Whittaker Creek (2023-2024) | Boat-wake experiments: wave time series (NetCDF), sensor locations (shapefile) | 4.9 GB | [10.4211/hs.ad353492d58a47fd8b4a07d4bd686e33](https://doi.org/10.4211/hs.ad353492d58a47fd8b4a07d4bd686e33) |

## Running the notebooks

The notebooks were last saved with Python 3.12.

1. Install the packages:

   ```
   pip install jupyter numpy pandas xarray netCDF4 matplotlib plotly chart-studio folium geopandas shapely requests pillow scipy scikit-learn cartopy
   ```

2. Download the data for the site from HydroShare, keeping the `GPS` and `Waves` folders together in one directory.
3. In the notebook, replace the placeholder path (`C:/your/directory/...`) with that directory.
4. Run the cells in order.

## Citation

If you use the data, please cite the dataset for the site you used:

> de Lima, A., Cardona, D., Miesse, T. W., Tahvildari, N., Shahabi, A., Ferreira, C. (2025). Nature-based climate resilience through shoreline transformation: Captain Sinclair's Recreational Area, VA, USA (2023-2024). HydroShare. https://doi.org/10.4211/hs.060dd0ad11834a2793494c6914eaecf1

> de Lima, A., Cardona, D., Miesse, T. W., Shahabi, A., Tahvildari, N., Ferreira, C. (2025). Nature-based climate resilience through shoreline transformation: Whittaker Creek, VA, USA (2023-2024). HydroShare. https://doi.org/10.4211/hs.ad353492d58a47fd8b4a07d4bd686e33

## Funding and disclaimer

This work was prepared by Celso Ferreira, Andre de Lima and Tyler Miesse using Federal funds under award NA18OAR4170083, Virginia Sea Grant College Program Projects R/72155Y and R/77877B, from the National Oceanic and Atmospheric Administration's (NOAA) National Sea Grant College Program, U.S. Department of Commerce. The statements, findings, conclusions, and recommendations are those of the author(s) and do not necessarily reflect the views of Virginia Sea Grant, NOAA, or the U.S. Department of Commerce.
