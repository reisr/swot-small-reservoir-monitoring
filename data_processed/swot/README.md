# SWOT Processed Data

The `swot/` directory contains the processed SWOT datasets used throughout the manuscript workflow.

## PIXC merged and bounding-box clipped CSVs

The directory `pixc_merged_bbx/` contains intermediate CSV files generated from the original SWOT L2_HR_PIXC and L2_HR_PIXCVec NetCDF products.

For each PIXC file, the corresponding PIXCVec file is identified using the SWOT product filename. PIXC and PIXCVec pixels are then merged using the radar-grid indices `azimuth_index` and `range_index`. The merged pixel cloud is subsequently clipped using reservoir-specific bounding boxes.

These CSVs preserve the original SWOT filename structure and are used as input for the dynamic field-mask selection workflow.

Original SWOT NetCDF products are not distributed in this repository.

---

## Vertical reference system

Both ellipsoidal and geoid-referenced elevations are preserved throughout the processing workflow.

SWOT PIXC heights are provided in the WGS84 ellipsoidal reference frame. Water surface elevations are first corrected for solid Earth tide, load tide, and pole tide effects. Geoid-referenced elevations are then obtained using the PIXC geoid correction variable (`geoid`):


```text
wse_ellipsoidal = height − solid_earth_tide − load_tide_fes − pole_tide

wse_geoid = WSE_ellipsoidal − geoid

```

Field water surface elevations are derived from Levelogger observations referenced to geodetic benchmarks established through GNSS surveys processed with the IBGE Precise Point Positioning (PPP) service. These elevations are initially stored as ellipsoidal heights and are consistent with the bathymetric surveys and reservoir contour masks used throughout the study.

For transparency and reproducibility, both ellipsoidal and geoid-referenced elevations are exported in the processed datasets. Geoid-referenced field elevations (field_wse_geoid) are obtained by applying the local geoid undulation provided in the official IBGE PPP processing report to the corresponding ellipsoidal elevations.

Examples include:

```text
field_wse_ellipsoid
field_wse_geoid = field_wse_ellipsoid − geoid_field_factor

wse_p_ellipsoid
wse_p_geoid

wse_vec_p_ellipsoid
wse_vec_p_geoid

wse_error_ellipsoid
wse_error_geoid
```

The official analyses, Random Forest training datasets, figures, tables, and manuscript results use:

```text
REFERENCE = "ellipsoid"
```

Geoid-referenced variables are retained for transparency and reproducibility.

---

## Reservoir clipping

Bounding boxes were intentionally defined larger than the maximum observed water extent in order to retain all potentially relevant SWOT pixels. Therefore, the files stored in `pixc_merged_bbx/` still contain off-water and surrounding-land pixels.

---

## Dynamic contour-mask selection

The files stored in `pixc_merged_bbx/` are intermediate products and are not directly used for the analyses presented in the manuscript.

In a subsequent processing step, dynamic reservoir masks derived from field bathymetric surveys are applied according to the observed water level at each SWOT overpass. This operation produces the final pixel selections stored in the `pixc/` and `pixcvec/` directories.

The dynamic masks are generated from reservoir contour polygons surveyed at 10-cm elevation intervals. For each SWOT overpass, the closest Levelogger observation is identified and the corresponding contour mask is selected. When an exact contour elevation is unavailable, the nearest higher contour is used.

---

## Final analysis datasets

### pixc

The `pixc/` directory contains the final pixel-cloud datasets used for Random Forest training, filter evaluation, water surface elevation retrieval, and all analyses presented in the manuscript.

Only pixels located inside the dynamically selected reservoir mask are retained.

### pixcvec

The `pixcvec/` directory contains the subset of PIXCVec observations associated with valid SWOT lake detections (`lake_id`) and located inside the same dynamic contour masks applied to PIXC.

Because PIXCVec observations are only available when SWOT successfully generates a vectorized lake product, the number of PIXCVec files may be smaller than the corresponding number of PIXC files for a given reservoir.

### lakesp

The `lakesp/` directory contains the processed LakeSP products associated with the monitored reservoirs.

These datasets are used for comparison against PIXC- and PIXCVec-derived water surface elevations and represent the standard SWOT lake-level product evaluated throughout the study.

### rf_dataset

The `rf_dataset/` directory contains the Random Forest training datasets generated in Notebook 04.

These datasets include:

* Predictor variables
* Continuous quality metrics
* Bitmask-derived quality flags
* Product attributes
* Field-reference elevations
* Error metrics
* Classification labels used for model training

The Random Forest datasets constitute the primary input used to train the filtering framework presented in the manuscript.

---

## Metadata

The `metadata/` directory stores auxiliary files generated during preprocessing, including records of PIXC products without matching PIXCVec files.

---

## Notes

* Original SWOT NetCDF products are not distributed in this repository.
* Reservoir contour masks, bathymetric datasets, Levelogger observations, and DEM figures are stored in `data_processed/field_reference/`.
* The variable `Altitude_m` currently remains in the exported CSV files for backward compatibility with downstream notebooks. Future versions may replace this field with the more explicit variables `field_wse_ellipsoid` and `field_wse_geoid`.
* Both ellipsoidal and geoid-referenced elevations are preserved in the processed datasets.
* Official manuscript analyses use ellipsoidal elevations.
* All reservoir names are standardized using lowercase folder names in the repository structure, while display names remain capitalized in figures and plots.
