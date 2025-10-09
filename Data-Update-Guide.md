# Updating the Underlying Data

This page explains how to manually update the **preprocessed bike node network data** used by the app.

---

## Overview

The app depends on preprocessed datasets stored in the `data/processed/` folder.  
These files (GeoJSON and Parquet) are normally **generated automatically** through a GitHub Actions workflow.  
The workflow downloads and processes regional extracts from **[Geofabrik OpenStreetMap data](https://download.geofabrik.de/)** and then creates a **pull request** containing the updated data.

In most cases, you do **not** need to update these files manually.  
However, if you want to regenerate or customize the data locally—for example, using different regions or filters—you can do so by running the provided processing scripts.  

Manual updates require **osmium** and **GDAL** to be installed on your system.

---

## Prerequisites

### Required Tools

#### 🧰 osmium-tool  
Used for filtering and extracting OpenStreetMap relations and nodes.  
- **Linux:**  
  ```bash
  sudo apt install osmium-tool
  ```
- **Windows:**

Install via **Conda** or **OSGeo4W** packages.

#### 🌍 GDAL (ogr2ogr)

Used for converting and merging intermediate OSM files into GeoPackages and GeoJSON.

- **Linux:**

  ```bash
  sudo apt install gdal-bin
  ```

- **Windows:**
Install **QGIS** or **OSGeo4W**, and set the following environment variables:

> - **Path**: folder containing ogr2ogr.exe, e.g. `C:\Program Files\QGIS 3.28.6\bin`
> - **GDAL_DATA**: folder containing `osmconf.ini`, e.g. `C:\Program Files\QGIS 3.28.6\apps\gdal\share\gdal`

---

## Running the Processing Scripts Manually
### 🪟 On Windows
From the repository root, run:
```bash
python -m scripts.geofabrik_processing
```
This Python script orchestrates the full data preparation pipeline.
It first executes the batch file `geofabrik_processing.bat`, which performs the initial preprocessing - downloading the Geofabrik extracts via **curl**, filtering and preprocessing them with **osmium**, and packaging intermediate results using **ogr2ogr** (GDAL). 

During this stage, the batch file reads a list of target regions from `scripts/geofabrik_file_list.txt`, which contains entries such as `belgium`, `netherlands` and `france/nord-pas-de-calais`. Each region name is appended to the base Geofabrik download URL. The inclusion of French and German border regions supplements the main Belgium and Netherlands datasets, ensuring that cross-border features (which are often cut off at administrative boundaries) are properly captured for a more complete network.

After this preprocessing step, the script continues to process the extracts with **osmium**, package the intermediate results with **ogr2ogr** (GDAL), and finally pass them to the Python layer for **post-processing in GeoPandas**.
This final step cleans, transforms, and aggregates the data before saving the outputs to the `data/processed/` directory, which contains two subfolders:

- `full/`: Includes the complete processed data covering Belgium + Netherlands (and border regions).
Intended for local runs where memory is not a constraint.
- `lite/`: A smaller subset containing only the Belgian network, used in the Render deployment to stay within the 512 MB RAM limit.

This structure ensures that the app can be run both locally (with full data) and on the hosted Render environment without exceeding resource limits.

### 🐧 On Linux

A Bash version of the preprocessing logic is available in `scripts/geofabrik_preprocessing.sh`.

This script performs the same **osmium** and **ogr2ogr** (GDAL) operations as the Windows batch file, but it does not handle downloading the raw Geofabrik extracts. 

In the automated workflow defined in `.github/workflows/update_geofabrik.yml`, the process is divided into three steps:

1. **Download** the Geofabrik extracts using curl (handled directly in the workflow YAML).
2. **Preprocess** the data using scripts/geofabrik_preprocessing.sh (osmium + ogr2ogr).
3. **Post-process** and export the final outputs using
   ```bash
   python -m scripts.geofabrik_processing
   ```
Because of this separation, the `scripts.geofabrik_processing` script is not currently intended to be run standalone on a local Linux system.
With minor modifications - mainly integrating the curl download step and `scripts/geofabrik_preprocessing.sh` - it could easily be adapted into a single, self-contained command similar to the Windows workflow.

---
## Automated Data Processing and Deployment

In normal operation, data updates are handled through GitHub Actions.  
The workflow **`.github/workflows/update_geofabrik.yml`** automates the end-to-end data build process — but it is **triggered manually**, not on a fixed schedule.  While the underlying bike node networks do change over time, the differences are usually minor, so it’s unnecessary to download and process all regional files frequently. Running the update a few times per year is typically sufficient.

The workflow performs the following steps:

1. **Set up the environment** with all required dependencies (osmium, GDAL, and Python libraries).  
2. **Download the Geofabrik extracts** for the defined regions.  
3. **Run the preprocessing and post-processing scripts** to rebuild the contents of `data/processed/`.  
4. **Commit the updated files** to a new branch and create a **pull request** for review.

Once the pull request is manually merged into the main branch, another workflow **`.github/workflows/release.yml`** is automatically triggered.  
This second workflow **deploys the updated app to Render**, ensuring that the hosted demo always runs with the latest available data.

This automated process ensures that updates are reproducible, version-controlled, and consistent between the local and hosted environments.
