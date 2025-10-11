# Technical Overview

## Stack
- **Language:** [Python 3.12+](https://www.python.org/)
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

## Notes
- Uses [EPSG:25831](https://spatialreference.org/ref/epsg/25831/) for cross-border metric calculations  
- [Render app](https://gpx-bike-node-matcher.onrender.com/) limited to 512 MB RAM in the free tier, so only Belgian data included
- [Geometry simplification](https://en.wikipedia.org/wiki/Ramer%E2%80%93Douglas%E2%80%93Peucker_algorithm) set to 10m tolerance, matching done using 20m buffer
