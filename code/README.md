# Code

This directory contains the notebooks used to preprocess SWOT observations, generate the Random Forest filtering framework, evaluate filter performance, and reproduce all figures and tables presented in the manuscript.

---

## Workflow Overview

The workflow can be executed either notebook-by-notebook or automatically through the master pipeline.
The processing chain is organized into sequential notebooks:

```text
code/notebooks/
├── 00_Run_Pipeline.ipynb
├── 01_Figure_Field_Reference_Dataset.ipynb
├── 02_Process_NetCDF_to_CSV_PIXC_PIXCVec_Merge_BBXClip.ipynb
├── 03_Apply_Dynamic_FieldMask_PIXC_PIXCVec.ipynb
├── 04_Prepare_RF_Dataset.ipynb
├── 05_Train_RF_FeatureImportance_Thresholds.ipynb
├── 06_Explore_Dataset_RF_Figures_Tables.ipynb
├── 07_Apply_RF_Filters_and_Build_TimeSeries.ipynb
└── 08_Postprocessing_panels_synthesis.ipynb
```

---

## Notebook Description

### 00_Run_Pipeline.ipynb

Master execution notebook used to run the complete workflow sequentially. By default, Notebook 02 is excluded from the execution sequence because it requires the original SWOT L2_HR PIXC and PIXCVec NetCDF products, which are not distributed with this repository.The remaining notebooks reproduce all published analyses using the archived processed datasets available through Zenodo.

The pipeline executes notebooks using the local Jupyter python3 kernel. Before running the pipeline, ensure that the desired environment (e.g., the Pixi environment described in the repository) is active.

---

### 01_Figure_Field_Reference_Dataset.ipynb

Generates figures describing the field-reference datasets, including bathymetry, contour masks, DEM visualizations, and monitoring information.
Only the Carrapateira field-reference figure is included in the main manuscript and distributed in the repository. Figures for the remaining reservoirs can be generated using this notebook.

Outputs:

* Field-reference figures

---

### 02_Process_NetCDF_to_CSV_PIXC_PIXCVec_Merge_BBXClip.ipynb

Converts SWOT PIXC and PIXCVec NetCDF products into CSV format, performs product merging, and clips observations using reservoir bounding boxes.
Update path_pixc and path_pixcvec to your local SWOT archive before running Notebook.

Outputs:

* `data_processed/swot/pixc_merged_bbx/`

---

### 03_Apply_Dynamic_FieldMask_PIXC_PIXCVec.ipynb

Applies dynamic contour masks derived from field observations and bathymetric surveys.

This notebook generates the final SWOT datasets used throughout the study.

Outputs:

* `data_processed/swot/pixc/`
* `data_processed/swot/pixcvec/`

---

### 04_Prepare_RF_Dataset.ipynb

Builds the Random Forest training dataset by combining SWOT attributes, quality flags, reference elevations, and error metrics.

Outputs:

* `data_processed/swot/rf_dataset/`

---

### 05_Train_RF_FeatureImportance_Thresholds.ipynb

Trains Random Forest models and extracts feature importance rankings and filtering thresholds.

Outputs:

* RF metrics tables
* RF importance tables
* RF threshold tables

---

### 06_Explore_Dataset_RF_Figures_Tables.ipynb

Explores pixel-level performance, error distributions, quality flags, and Random Forest predictors.

Outputs:

* Manuscript figures
* Supporting-information figures
* Summary tables

---

### 07_Apply_RF_Filters_and_Build_TimeSeries.ipynb

Applies all filtering strategies and generates reservoir-level water surface elevation time series.

Outputs:

* Filtered pixel datasets
* Reservoir-level plots
* RMSE tables
* Filter diagnostics
* Performance summaries

---

### 08_Postprocessing_panels_synthesis.ipynb

Generates manuscript-ready tables, ranking analyses, figure panels, and synthesis products.

Outputs:

* Manuscript tables
* Supporting-information tables
* Ranking figures
* Figure panels

---

## Recommended Execution Order

For full reproducibility:

```text
01 → 02 → 03 → 04 → 05 → 06 → 07 → 08
```

For users interested only in reproducing manuscript figures and tables from the processed datasets:

```text
04 → 05 → 06 → 07 → 08
```

---

## Vertical Reference System

The workflow preserves both ellipsoidal and geoid-referenced elevations.

Official manuscript analyses use:

```python
REFERENCE = "ellipsoid"
```

Geoid-referenced variables are retained for transparency and reproducibility.

---

## Reproducibility

The notebooks contained in this directory reproduce all figures, tables, ranking analyses, Random Forest models, and filtering experiments distributed in the repository.
