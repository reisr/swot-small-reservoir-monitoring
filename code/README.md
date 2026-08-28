# Code

This directory contains the complete computational workflow developed for the manuscript:

> **Oliveira, R. R. A., Gosset, M., & Martins, E. S. R.**
> *Random Forest–Guided Filtering of SWOT Pixel Cloud Data for Monitoring Very Small Reservoirs in Semiarid Brazil.*

The workflow preprocesses SWOT observations, builds the Random Forest filtering framework, evaluates filter performance, applies the selected filtering strategy to an independent reservoir dataset, and reproduces the figures, tables, and analyses presented in the manuscript.

---

# Repository Organization

The complete workflow is distributed across complementary resources to ensure long-term preservation, reproducibility, and version control.

| Resource | Description |
|----------|-------------|
| **GitHub repository** | Active development of the workflow, documentation, and version control |
| **Software archive (Zenodo)** | Archived software release associated with this workflow |
| **Processed datasets (Zenodo)** | Processed SWOT observations, reference datasets, and independent-test datasets required to reproduce the analyses. DOI: 10.5281/zenodo.21074604 |
| **Filter outputs (Zenodo)** | Intermediate Random Forest filtering products used throughout the workflow. DOI: 10.5281/zenodo.21076058 |
| **Original SWOT products** | Publicly available through CNES Hydroweb.Next and NASA Earthdata |

The GitHub repository hosts the active development of the workflow, whereas archived software releases and processed datasets are preserved in Zenodo to ensure long-term reproducibility. The original SWOT Level-2 products are publicly distributed through CNES Hydroweb.Next and NASA Earthdata.

Processed independent-test datasets required to reproduce the downstream analyses are archived in Zenodo, while the original SWOT PIXC products needed to repeat the PLD-based source-data selection must be obtained separately.

Updated versions of the Zenodo records include the independent-evaluation datasets while preserving the repository directory structure.

---

# Workflow Overview

The workflow can be executed either notebook-by-notebook or automatically through the master pipeline for the core development analysis.

```text
code/notebooks_original/
├── 00_Run_Pipeline.ipynb
├── 01_Figure_Field_Reference_Dataset.ipynb
├── 02_Process_NetCDF_to_CSV_PIXC_PIXCVec_Merge_BBXClip.ipynb
├── 03_Apply_Dynamic_FieldMask_PIXC_PIXCVec.ipynb
├── 04_Prepare_RF_Dataset.ipynb
├── 05_Train_RF_FeatureImportance_Thresholds.ipynb
├── 06_Explore_Dataset_RF_Figures_Tables.ipynb
├── 07_Apply_RF_Filters_and_Build_TimeSeries.ipynb
├── 08_Postprocessing_panels_synthesis.ipynb
└── 09_Apply_RF_Filter_Independent_Test.ipynb
```

---

# Notebook Description

## 00_Run_Pipeline.ipynb

Master notebook used to execute the core development workflow sequentially.

By default, Notebook 02 is excluded because it requires the original SWOT Level-2 HR PIXC and PIXCVec NetCDF products, which are not redistributed with the GitHub repository.

The remaining development notebooks reproduce the reported analyses directly from the archived processed datasets available through Zenodo.

The pipeline executes notebooks using the local Jupyter `python3` kernel. Ensure that the Pixi environment (or an equivalent environment) is active before execution.

Notebook 09 is executed separately because it performs the independent evaluation after the model-development workflow has been completed.

---

## 01_Figure_Field_Reference_Dataset.ipynb

Generates figures describing the field-reference datasets, including:

- bathymetry;
- contour masks;
- DEM visualizations;
- field monitoring information.

Only the Carrapateira figure is distributed with the repository because it is the one used in the manuscript. Figures for the remaining reservoirs can be reproduced using this notebook.

Outputs:

- Field-reference figures

---

## 02_Process_NetCDF_to_CSV_PIXC_PIXCVec_Merge_BBXClip.ipynb

Processes the original SWOT Level-2 HR PIXC and PIXCVec NetCDF products by:

- converting NetCDF to CSV;
- merging PIXC and PIXCVec products;
- clipping observations using reservoir bounding boxes.

Before execution, update the local paths pointing to the downloaded SWOT products.

Outputs:

- `data_processed/swot/pixc_merged_bbx/`

---

## 03_Apply_Dynamic_FieldMask_PIXC_PIXCVec.ipynb

Applies dynamic contour masks derived from field observations and bathymetric surveys.

This notebook produces the processed SWOT datasets used throughout the model-development workflow.

Outputs:

- `data_processed/swot/pixc/`
- `data_processed/swot/pixcvec/`

---

## 04_Prepare_RF_Dataset.ipynb

Builds the Random Forest training dataset by combining:

- SWOT attributes;
- quality flags;
- field-reference elevations;
- error metrics.

Outputs:

- `data_processed/swot/rf_dataset/`

---

## 05_Train_RF_FeatureImportance_Thresholds.ipynb

Trains Random Forest models and derives:

- feature importance rankings;
- filtering thresholds;
- model performance statistics.

Outputs:

- RF metrics tables
- RF importance tables
- RF threshold tables

---

## 06_Explore_Dataset_RF_Figures_Tables.ipynb

Explores pixel-level performance and Random Forest predictors.

Outputs:

- Manuscript figures
- Supporting Information figures
- Summary tables

---

## 07_Apply_RF_Filters_and_Build_TimeSeries.ipynb

Applies all filtering strategies and generates reservoir-level water surface elevation time series.

The time-series workflow includes the same within-pass statistical cleaning and temporal IQR filtering subsequently retained in the independent evaluation.

Outputs:

- Filtered pixel datasets
- Reservoir-level plots
- RMSE tables
- Filter diagnostics
- Performance summaries
- Time-series audit products

---

## 08_Postprocessing_panels_synthesis.ipynb

Produces publication-ready synthesis products.

Outputs:

- Manuscript tables
- Supporting Information tables
- Ranking figures
- Figure panels

---

## 09_Apply_RF_Filter_Independent_Test.ipynb

Applies the selected RF-guided filtering strategy to an independent set of reservoirs without Random Forest retraining or threshold recalibration.

The notebook uses SWOT Prior Lake Database (PLD) reservoir polygons to identify native PIXC observations and applies the frozen filtering strategy selected during model development.

The main PIXC processing sequence is:

```text
PLD reservoir polygon
        ↓
PIXC spatial selection
        ↓
Frozen RF-guided filter
        ↓
Within-pass statistical cleaning
(P10–P90 and ±2σ)
        ↓
Weighted cycle-level WSE
        ↓
Temporal IQR filtering
        ↓
Independent temporal coverage assessment
```

LakeSP observations are processed independently and compared with PIXC Filtered temporal coverage.

Where local-agency water-level records are available but do not share a common GNSS-based vertical datum with SWOT, relative performance is evaluated by removing a product-specific median offset from the SWOT–reference residuals before computing the relative WSE metrics.

Governo reservoir, which belongs to the original development dataset, is additionally processed as a development control. Its PLD-based PIXC Filtered series is compared with the original dynamic-mask series and LakeSP using the same field WSE reference. Absolute accuracy is evaluated using the development metrics, including Sigma68 of absolute WSE error and RMSE.

Inputs:

- `data_processed/independent_test/lakesp/`
- `data_processed/independent_test/reference_wse/`
- PLD reservoir database
- Original SWOT PIXC observations, obtained separately from CNES Hydroweb.Next or NASA Earthdata when reproducing the PLD-based spatial-selection step from source data

Intermediate outputs:

- `data_processed/independent_test/processed/pixc_pld_filtered.csv`
- `data_processed/independent_test/processed/pixc_wse_cycle.csv`

Final outputs:

- `results/independent_test/figures/`
- `results/independent_test/tables/`

---

# Recommended Execution

## Core development workflow

```text
01 → 02 → 03 → 04 → 05 → 06 → 07 → 08
```

Notebook 02 is optional when the processed datasets distributed through Zenodo are used.

## Reproducing the development analyses from the archived datasets

```text
04 → 05 → 06 → 07 → 08
```

## Independent evaluation

After the development workflow and selected filter are available:

```text
09
```

The independent evaluation must not be used to retrain the Random Forest model or recalibrate the selected filter thresholds.

---

# Vertical Reference System

The workflow preserves both ellipsoidal and geoid-referenced elevations.

All analyses presented in the manuscript use:

```python
REFERENCE = "ellipsoid"
```

Geoid-referenced variables are retained for transparency, comparison, and reproducibility.

For the independent evaluation, local-agency WSE observations are treated as relative temporal references when no direct common geodetic datum is available. Governo is evaluated directly against the original field reference in the common ellipsoidal vertical reference used during model development.

---

# Reproducibility

This workflow reproduces:

- Random Forest models;
- feature importance rankings;
- filtering thresholds;
- reservoir time series;
- manuscript figures;
- Supporting Information figures;
- manuscript tables;
- Supporting Information tables;
- independent-test reservoir time series;
- independent temporal-coverage comparisons;
- independent relative WSE performance metrics;
- PLD versus dynamic-mask development-control evaluation for Governo.

The core workflow has been successfully validated from a clean repository clone on:

- Windows 11;
- Ubuntu 22.04 LTS;
- HAWK High-Performance Computing (HPC) environment.

Using the Pixi-managed software environment together with the archived Zenodo datasets reproduces the reported results without requiring machine-specific repository path modifications.

Updated Zenodo datasets preserve the directory structure required by Notebook 09, allowing the independent evaluation to be executed within the same software environment and repository organization.

For complete installation and execution instructions, see **USER_GUIDE.md**.