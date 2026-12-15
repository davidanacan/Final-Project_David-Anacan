# Tree canopy and summer surface temperatures in Oakland

**Author** David Anacan  
**Course** ESPM 157, UC Berkeley

[![Notebook Check](https://github.com/davidanacan/FInal-Project_David-Anacan/actions/workflows/blank.yml/badge.svg)](https://github.com/davidanacan/FInal-Project_David-Anacan/actions/workflows/blank.yml)

## Research question

Did Oakland census tracts with more tree canopy tend to have cooler daytime land surfaces during summer 2021? As summers get hotter, this local comparison helps identify where hotter surfaces and sparse tree cover overlap.

## Findings

Across 116 analyzed census tracts, 10 percentage points more tree canopy was associated with about **2.04 °C lower daytime land surface temperature**. Of those tracts, **40** had both above-median surface temperatures and below-median canopy cover. The model describes an association across tracts. Estimating the cooling from new trees would require accounting for factors such as pavement, elevation, and proximity to the bay.

## Explore the results

- [Analysis notebook](Oakland_Heat_and_Tree_Canopy.ipynb)
- [Results page](output/index.html) and [interactive map](output/map.html). Open these HTML files in a browser after downloading the repository. Keep the files in the `output/` folder together.
- [Scatterplot](output/canopy_temperature.png) and [tract-level results](output/tract_results.csv)

## Data and methods

The analysis combines June–August 2021 Landsat 8 observations into a median daytime temperature for each location with enough clear readings. It uses the same valid locations to average temperature and canopy cover within each census tract clipped to Oakland. A linear regression summarizes the relationship across tract averages.

- [USGS Landsat 8 Collection 2 Level-2 via Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2)
- [USDA Forest Service NLCD tree canopy cover, 2021](https://data.fs.usda.gov/geodata/rastergateway/treecanopycover/)
- [U.S. Census Bureau TIGER/Line boundaries, 2020](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html)

## Reproduce the analysis

From the repository folder, install the dependencies with `python -m pip install -r requirements.txt`. Open the notebook with the same Python environment and run the cells from top to bottom. The analysis retrieves source data over the internet and writes its results to `output/`.

## AI use

I used OpenAI’s ChatGPT (Codex) to help develop the project proposal, write and run the Python analysis, create the scatterplot and map, and draft explanations for the notebook. The model narrowed down places of interest within the United States that are affected by urban heating, and I had to decided to research Oakland as it is local.

The first AI-generated analysis counted fragments of two census tracts as separate tracts. ChatGPT identified the duplicate IDs during a check, updated the code to combine fragments with the same tract ID, and reran the analysis. The final model used 116 of the 118 distinct tracts that intersect Oakland.

My contribution was cross-checking the sources within Oakland area to be used within the data tables, I ran the notebook in Datahub; ensuring that the notebook ran from top to bottom without any errors. All interpretations and captions of data sets were made by me