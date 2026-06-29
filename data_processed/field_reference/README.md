# Field Reference Dataset

This directory contains the field-based reference datasets used for calibration and validation of SWOT-derived water surface elevation (WSE) estimates.

The dataset includes:

* Continuous in situ WSE monitoring obtained from Levelogger sensors;
* Bathymetric surveys conducted within the reservoirs;
* Inundation contour masks derived from high-resolution digital elevation models (DEMs);
* Dam masks used for visualization and spatial analyses;
* DEM overview figures used for documentation and figure generation.

---

## Reservoirs

The field reference dataset includes eight reservoirs located in the semi-arid region of Ceará State, northeastern Brazil.

| Reservoir    | Reservoir ID | Longitude | Latitude | Amin (km²) | Amax (km²) | SWOT Pass Tile |
| ------------ | ------------ | --------: | -------: | ---------: | ---------: | -------------- |
| Carrapateira | 6320022862   |   -40.633 |   -5.249 |       0.04 |       0.06 |        20_164L |
| Convento     | 6320024182   |   -40.713 |   -5.265 |       0.08 |       0.11 |        20_164L |
| Deserto      | 6320023772   |   -40.662 |   -4.707 |       0.12 |       0.12 |        20_163L |
| Governo      | 6320027232   |   -40.841 |   -5.331 |       0.26 |       0.31 |        20_164L |
| Marcelo      | 6320024622   |   -40.685 |   -5.179 |       0.22 |       0.40 |        20_164L |
| Palmares     | 6320029102   |   -40.502 |   -5.297 |       0.43 |       0.46 |        20_164L |
| Varzea       | 6320019482   |   -40.736 |   -5.554 |       0.88 |       1.04 |        20_164L |
| Violete      | 6330149942   |   -40.646 |   -5.039 |       1.99 |       3.16 |        20_163L |

---

## Directory Structure

Each reservoir contains the following subdirectories:

```text
reservoir_name/
├── CSVs/
│   ├── {reservoir_id}_bathy.csv
│   └── {reservoir_id}_levelogger.csv
│
├── shapefiles/
│   ├── {reservoir_id}_contours_10cm.*
│   └── {reservoir_id}_dam_mask.*
│
└── DEM_figure/
    └── {reservoir_name}_dem.jpg
```

---

## Levelogger Time Series

The Levelogger datasets distributed in this repository were subsetted to the temporal window used in this study:

**20 March 2023 09:00:00 to 30 July 2023 23:30:00**

All original variables were preserved and only records outside the study period were removed. "Depth_m" represents the absolute depth registered by the transductors Solinst (Levelogger M20) compensated with local barologgers and "WSE_m" represents the water surface elevation linked to the reservoir absolute elevations of the local RNs.

Differences in the number of observations among reservoirs are expected and primarily reflect differences in sensor deployment and retrieval dates during field campaigns. Therefore, some reservoirs contain shorter valid monitoring periods within the common study window.

The original continuous monitoring records are maintained in the institutional database and are not required to reproduce the analyses presented in this manuscript.

---

## Bathymetric Surveys

Bathymetric datasets contain surveyed elevation points collected during field campaigns at the same day of the drone survey and were used to support:

* Reservoir characterization;
* DEM construction;
* Area-elevation analyses;
* Dynamic contour-mask generation.

"Altitude_m" represents the water surface elevation linked to the reservoir absolute elevations of the same local RNs.

---

## Inundation Contours

The contour masks correspond to inundation extents generated at 10 cm elevation intervals from high-resolution DEMs (bathy + drone survey) and constitute the reference dataset used for area-elevation analyses.

Source:

* Funceme/IRD SWOT Cal/Val Ceará field campaigns;
* DEM processing workflow developed for reservoir monitoring.

Files:

```text
{reservoir_id}_contours_10cm.*
```

---

## Dynamic Contour-Mask Selection

The inundation contours are used to construct the dynamic reservoir masks applied to SWOT observations.

For each SWOT overpass:

1. The closest Levelogger observation is identified;
2. The corresponding reservoir water level is obtained;
3. The nearest available contour polygon is selected;
4. Only SWOT pixels located within the selected contour are retained.

When an exact contour elevation is unavailable, the nearest higher contour is used.

This procedure is implemented in Notebook 03 and generates the final masked datasets distributed in:

```text
data_processed/swot/pixc/
data_processed/swot/pixcvec/
```

---

## Dam Masks

Dam masks represent the maximum reservoir extent associated with the dam structure and are used for visualization and spatial masking procedures. In reservoirs with flat terrain and shallow depth, the maximum flooded area in some reservoirs may differ from the area delimited by the dam.

Files:

```text
{reservoir_id}_dam_mask.*
```

---

## DEM Figures

To reduce repository size, full-resolution DEM rasters are not distributed.

Instead, overview DEM figures are provided for documentation and visualization purposes.

The DEM-derived contour masks included in this repository are sufficient to reproduce the analyses presented in this study.

Files:

```text
DEM_figure/{reservoir_name}_dem.jpg

---

## Vertical Reference System

Field elevations are derived from geodetic benchmarks established through GNSS surveys processed with the IBGE Precise Point Positioning (PPP) service.

Both ellipsoidal and geoid-referenced elevations are preserved throughout the workflow.

Examples include:

```text
field_wse_ellipsoid
field_wse_geoid
```

The official analyses, figures, tables, Random Forest training datasets, and manuscript results use:

```text
REFERENCE = "ellipsoid"
```

Geoid-referenced elevations are retained for transparency and reproducibility.

---

## Reproducibility Notes

The field-reference datasets provided in this repository are sufficient to reproduce:

* Water Surface Elevation (WSE) validation;
* Reservoir area-elevation analyses;
* Dynamic contour-mask selection;
* SWOT performance assessment;
* Figures and tables relying on in situ observations and field-derived reference data.

Intermediate DEM processing products, raw aerial surveys, and full-resolution DEM rasters are not required to reproduce the results presented in the manuscript and are therefore not distributed in this repository.

---

## Notes

* Original field notebooks and raw survey files are not distributed in this repository.
* Original DEM rasters are not distributed in this repository.
* The contour masks included here correspond to the versions used to generate all manuscript results.
* These datasets are required for the dynamic masking workflow implemented in Notebooks 03–08.
