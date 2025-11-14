# Technical Overview

## Stack
- **Language:** [Python 3](https://www.python.org/)
- **Framework:** [Dash (Plotly)](https://dash.plotly.com/)  
- **Deployment:** [Render](https://render.com/) (Python 3 environment)  
- **Geospatial libs:** [GeoPandas](https://geopandas.org/en/stable/), [Shapely](https://shapely.readthedocs.io/en/stable/), [Osmium](https://osmcode.org/osmium-tool/), [GDAL](https://gdal.org/en/stable/programs/ogr2ogr.html#ogr2ogr)  
- **Data formats:** [GeoJSON](https://geojson.org/) / [Parquet](https://parquet.apache.org/)

## Data Flow
1. Download [Geofabrik extracts](https://download.geofabrik.de/europe.html) (Belgium, Netherlands + bordering French & German regions)
2. [Filter OSM tags](https://wiki.openstreetmap.org/wiki/Tag:network%3Drcn) for `rcn` (regional cycling networks)
3. Build node + segment GeoDataFrames
4. Match GPX tracks to segments using [spatial buffer](https://pro.arcgis.com/en/pro-app/latest/tool-reference/analysis/buffer.htm) + [intersection](https://pro.arcgis.com/en/pro-app/latest/tool-reference/analysis/intersect.htm) thresholds
5. Export aggregated stats for visualization in Dash

## Repository Structure
```
app/
 ├── dash_app.py                        # Main Dash application (layout, callbacks, and server)
 ├── constants.py                       # App-wide constants for styling, map settings, and JS integration
 ├── geoprocessing.py                   # Core geospatial processing functions (buffering, matching, etc.)
 ├── utils.py                           # App utilities for versions, Plotly setup, tooltips, and charts
 ├── assets/                            # Static assets automatically served by Dash
 │    ├── dashExtensions_default.js     # Custom JavaScript functions used by the app
 │    └── repo-icon.png                 # Application icon displayed in header
 └── static/                            # Static files for documentation and sample data
      └── sample/                       # Example GPX datasets used for demos and testing
           ├── README.md                # Describes the sample ZIP files
           └── sample_rides_<city>.zip  # Example GPX datasets for demo or testing

assets/
 └── images/                        # Images used in the README and documentation (not served by Dash)

core/
 ├── common.py                      # Shared configuration and constants used by both app and data scripts
 └── conversion.py                  # File conversion and Geofabrik preprocessing utilities (OSM → GeoJSON/Parquet)

data/
 ├── processed/                     # Final processed data used by the app
      ├── full/                     # Combined Belgian + Dutch node network (used for local or offline runs)
      ├── lite/                     # Belgium-only network (used for the deployed Render app with 512 MB RAM limit)
      └── DATA_VERSION              # Text file containing the current data version tag (YYMMDD)

examples/
 ├── dash_demo/                     # Minimal demo Dash app
      ├── assets/                   # Images used by the app
      ├── dash_demo.ipynb           # Jupyter notebook containing the app
      └── README.md                 # Describes the Dash demo
 ├── qgis_demo/                     # QGIS project that illustrates how the GPX track matching works
      ├── qgis_demo.zip             # Contains the QGIS project and files
      └── README.md                 # Describes the QGIS demo

scripts/
 ├── geofabrik_date.py              # Helper script to retrieve the latest Geofabrik extract date
 ├── geofabrik_file_list.txt        # List of regional Geofabrik extracts to process (e.g., BE, NL, FR)
 ├── geofabrik_processing.sh        # Shell script for Linux-based Geofabrik download & preprocessing
 ├── geofabrik_processing.bat       # Batch script for Windows-based Geofabrik preprocessing
 ├── geofabrik_main.py              # Main orchestrator script for downloading, processing, and saving all Geofabrik outputs
 └── generate_sample_gpx.py         # Script generating synthetic GPX rides (via OpenRouteService) for testing/demo use

.github/
 └── workflows/                     # GitHub Actions for automation
      ├── update_geofabrik.yml      # Workflow for automated Geofabrik data update
      └── deploy_render.yml         # Workflow for building and deploying the app on Render

requirements.txt                    # Python dependencies for the environment
VERSION                             # Repository or application version identifier
```

## Notes
- Uses [EPSG:25831](https://spatialreference.org/ref/epsg/25831/) for cross-border metric calculations  
- [Render app](https://gpx-bike-node-matcher.onrender.com/) limited to 512 MB RAM in the free tier, so only Belgian data included
- [Geometry simplification](https://en.wikipedia.org/wiki/Ramer%E2%80%93Douglas%E2%80%93Peucker_algorithm) set to 10m tolerance, matching done using 20m buffer and a minimum overlap ratio of 75%
- Performance: optional concurrency (for large ZIP files) disabled on Render due to memory limit
- Data versions: 'Full' vs 'Lite' processed datasets based on run environment
- The sample ZIP files are [generated using OpenRouteService](Generating-Sample-GPX-Data), creating fictitious GPX rides that mostly start from a chosen "home city" in Belgium to illustrate typical cycling patterns for testing and demos.
- The app runs heavy GPX and network-matching tasks in a [background thread](Background-Processing), keeping the Dash interface responsive and allowing users to track progress or cancel processing at any time
