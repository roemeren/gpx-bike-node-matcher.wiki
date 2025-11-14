# 🧾 Version History

A chronological overview of key releases and functional updates for the **Bike Node Network Matcher** app.

## **v1.1.3** — *Refine QGIS project for published web map + add simple Dash demo*
**Release date:** 14-Nov-2025  
**Type:** Patch update

- Clean up QGIS project for publication as a web map using [`qgis2web` plugin](https://plugins.qgis.org/plugins/qgis2web/)
- Add simple demo Dash app to examples folder

---

## **v1.1.2** — *Refactor: split year slider update + clarify `btn_disabled` mappings*
**Release date:** 05-Nov-2025  
**Type:** Patch update

- Moved year slider initialization into separate callback (`update_year_slider`) for better separation of concerns from progress polling logic.
- Added inline comments to clarify which components each `btn_disabled` value controls (process, download, upload, sample file inputs).

---

## **v1.1.1** — *Isolate tooltips per user session and unify cleanup logic*
**Release date:** 02-Nov-2025  
**Type:** Patch update

- Store `_tooltips_html` in a per-user dictionary, consistent with `_processing_threads` and `_stop_events`
- Generalize cleanup step to remove all per-session data (threads, events, tooltips) after completion or cancellation

---

## **v1.1.0** — *Optimize geoprocessing for LITE version and improved asset handling*
**Release date:** 02-Nov-2025  
**Type:** Minor update  

- Apply lighter geoprocessing settings and dissolve geometries for the LITE version
- Add extra memory usage logging for debugging and optimization
- Move GeoJSON files to the `assets/` folder and serve them directly to reduce memory load
- Compress GeoJSONs as `.gz` for smaller file sizes and faster loading
- Split simplification tolerance into separate constants for network and track layers for finer control

---

## **v1.0.0** — *Multi-user support and path safety improvements*
**Release date:** 29-Oct-2025  
**Type:** Major update  

- Add per-user progress_data
- Replace global thread objects with per-user dictionaries (_processing_threads, _stop_events)
- Introduce session-based user IDs via startup callback with uuid
- Adjust file input/output paths for per-session storage and logging of renamed outputs
- Simplify unzipping logic
- Sanitize output file names to avoid download link errors

---

## **v0.7.0** — *Cooperative Cancellation*
**Release date:** 29-Oct-2025  
**Type:** Feature update  

- Added **Cancel** button for safe interruption of processing tasks  
- Implemented `_stop_event` for **cooperative thread cancellation**  
- Added temporary *"Cancelling…"* state and final cancellation message  
- Improved status handling and progress UI synchronization  

---

## **v0.6.1** — *Key Control Tooltips*
**Release date:** 14-Oct-2025  
**Type:** Feature update 

- Add helpful tooltips for Reset Map, Track Focus, and slider controls

---

## **v0.6.0** — *Layout, File Handling & Processing Improvements*
**Release date:** 14-Oct-2025  
**Type:** Minor update 

- Refactor layout: moved header into right panel and extended left panel to full height  
- Optimize file handling and tab logic for smoother switching and reduced overhead  
- Replace matched flag with detailed segment and node counts for improved KPIs  
- Enhance processing flow: dynamically disabled tabs and refined map controls  

---

## **v0.5.1** — *Layout, File Handling & Processing Improvements*
**Release date:** 13-Oct-2025  
**Type:** Patch update

- Disabled sample file dropdown during processing to prevent conflicts  
- Generated smaller sample datasets for faster loading and testing  
- Refined line chart tooltip for clearer data display   

---

## **v0.5.0** — *Dynamic GPX Generation & UI Enhancements*
**Release date:** 13-Oct-2025  
**Type:** Feature update

- Added OpenRouteService-based GPX generator to create realistic sample bike rides across Belgium  
- Introduced dynamic year slider range based on processed GPX data for adaptive filtering  
- Enhanced dashboard UI: compacted left panel, added icons to KPI cards, and refined chart tooltips  
- Extended app structure with tabbed file selection and improved sample data management  

---

## **v0.4.2** — *Layout & Deployment Tweaks*
**Release date:** 11-Oct-2025  
**Type:** Patch Update

- Improved header layout and styling for a cleaner look  
- Renamed GitHub Actions workflow to `deploy_render.yml` for clarity  
- Adjusted requirements and minor padding settings in Dash app  
- Restored print statement in `geofabrik_date.py` for debugging consistency

---
## **v0.4.1** — *Progress Logic & Visual Enhancements*
**Release date:** 11-Oct-2025  
**Type:** Feature Update

- Improved progress handling with clearer early-exit logic and 3s completion delay  
- Added repo icon and project link to app and README for better presentation  
- Enhanced visuals: added marks to year slider and spike lines to line chart  
- Refactored functions and scripts for improved readability and consistency  

---

## **v0.4.0** — *Interactive Coverage Chart & Data Improvements*
**Release date:** 08-Oct-2025 
**Type:** Minor Update

- Added interactive coverage chart with cumulative and aggregate network views  
- Implemented detection of newly discovered nodes and segments by date range  
- Unified and simplified date handling across data preparation steps  
- Improved chart usability with labeled points, persistent legend, and clearer color scheme 

---

## **v0.3.0** — *Layout Overhaul & New KPIs*
**Release date:** 07-Oct-2025 
**Type:** Minor Update

- Redesigned dashboard layout with side panel controls, tabbed stats, and updated tooltips  
- Replaced date pickers with a year range slider for simplified filtering  
- Added GPX track matched flag and KPI to dashboard metrics  
- Improved visual design with Segoe UI font and refined tables and map layout  

---

## **v0.2.0** — *NL Integration & Multi-Region Processing*
**Release date:** 06-Oct-2025 
**Type:** Minor Update

- Expanded coverage to include the Netherlands with proper border handling  
- Introduced full and lite dataset exports for flexible app deployment  
- Unified CRS handling and ensured deterministic deduplication across regions  
- Enhanced automation: multi-region workflow updates, improved caching, and refined logging

---

## **v0.1.1** — *Code Cleanup & Constants Refactor*
**Release date:** 02-Oct-2025 
**Type:** Patch Update

- Centralized app constants in `constants.py` for clearer structure  
- Renamed and regrouped variables for consistency and readability  
- Cleaned up docstrings and improved tooltip labeling across the app

---
## **v0.1.0** — *Initial Release*
**Release date:** 02-Oct-2025 

- First functional version of the app with core processing and visualization features 


