# Generating Sample GPX Data with OpenRouteService

This page describes how to generate synthetic GPX rides for testing the app without uploading personal GPX data.

## Overview

The script `scripts/generate_sample_gpx.py` automatically generates a set of random synthetic bike rides across Belgium using the **OpenRouteService (ORS)** API.  
Each route is saved as a `.gpx` file with artificial timestamps and then zipped into a single archive for convenient import into the app.

Example output:

```
data/sample/
├── README.md
└── sample_rides_ors_Mechelen.zip
```

The resulting ZIP file can be used in the app just like a user-uploaded GPX archive.

---

## How It Works

- The script uses ORS's `cycling-regular` profile to compute realistic bike routes between random start and end points within Belgium.  
- Coordinates are generated randomly inside a triangle roughly covering the Belgian territory.  
- Each GPX track includes timestamps based on a simulated average cycling speed (≈20 km/h).  
- A fixed random seed is used by default for **reproducible results**.  
- All generated GPX files are automatically zipped, and the originals are deleted after packaging.

---

## Configuration

The main configuration options are defined at the top of the script and control how synthetic GPX rides are generated.  
Below is a summary of the key parameters:

- **ORS_API_KEY** — your personal key from [openrouteservice.org](https://openrouteservice.org/dev/#/signup).  
- **N_RIDES** — number of GPX rides to generate per run.  
- **DIST_RANGE_KM** — target distance range (in kilometers) for generated routes.  
- **USE_FIXED_SEED / FIXED_SEED** — whether to use a fixed random seed for partially reproducible results (API responses may still vary slightly).  
- **HOME_LOCATIONS** — predefined “home bases” across Belgium (e.g. Mechelen, Kortrijk, Liège) from which local rides can originate.  
- **HOME / HOME_LOCATION** — selects the active home base for the current generation run.  
- **HOME_RADIUS_KM** — defines the local radius (in km) around the selected home within which most rides start.  
- **HOME_PROB** — proportion of rides that begin near the home location (e.g. 0.7 = 70%).  
- **ZIP_NAME** — output filename automatically includes the active home (e.g. `sample_rides_ors_Mechelen.zip`).  
- **OUTPUT_DIR** — target folder where all generated ZIPs are stored (`data/sample/`).  

By changing the `HOME` parameter before running the script, you can generate different datasets centered around multiple regions, each saved under its own ZIP file.

---

## Running the Script

You can execute the script manually:

```
python scripts/generate_sample_gpx.py
```
Each run generates a ZIP file corresponding to the selected `HOME` location.

To create multiple sample datasets (for example, for different regions), simply update the `HOME variable at the top of the script before running again:

```python
HOME = "Kortrijk"
```

This will produce files like:

```
data/sample/
 ├── sample_rides_ors_Mechelen.zip
 ├── sample_rides_ors_Kortrijk.zip
 └── sample_rides_ors_Liège.zip
```

The script will:
1. Log the random seed used.  
2. Generate up to *N_RIDES* GPX routes (some may fail if ORS returns an error).  
3. Create a single ZIP file `sample_rides_ors_<region>.zip` inside `data/sample/`.  
4. Clean up all intermediate `.gpx` files after zipping.  
5. Write a short README.md summarizing the configuration.

Example console output:

    🧩 Using random seed: 42 (USE_FIXED_SEED=True)
    ✅ Saved ride_001.gpx (~42.3 km, 812 pts)
    ✅ Saved ride_002.gpx (~67.1 km, 924 pts)
    📦 Created data/sample/sample_rides_ors.zip with 48 rides (out of max 50).
    ✅ Cleanup complete — only ZIP and README remain.

---

## Using the Sample Data in the App

In the Dash app, select the “**Use Sample Dataset**” tab, then choose `sample_rides_ors.zip` from the dropdown.  
Click **Process ZIP** to process and visualize the synthetic GPX rides.

This feature is useful for:
- Demonstrations and screenshots.  
- Testing the pipeline without sharing personal data.  
- Verifying processing performance and map rendering.

---

## Notes

- OpenRouteService limits free accounts to a certain number of requests per day. If many rides fail with '429 Too Many Requests', reduce `N_RIDES` or add delays between calls.
- The generated GPX data are **synthetic** and intended for development or demo purposes only.
To make it more realistic, the script could be extended to for example generate circular rides (e.g., using 3-4 waypoints forming a loop back to the start) or simulate multi-day trips where the endpoint of one ride becomes the starting point of the next day’s route.
- With a fixed seed the start/end points are reproducible, but the actual routes, and even the final count, can slightly vary between runs due to ORS API variability (rate limits, transient errors, or routing updates).