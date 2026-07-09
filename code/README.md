# Code

This directory contains the complete computational workflow developed for the manuscript:

> **Oliveira, R. R. A., Gosset, M., & Martins, E. S. R.**
> *Random Forest–Guided Filtering of SWOT Pixel Cloud Data for Monitoring Very Small Reservoirs in Semiarid Brazil.*
> *Water Resources Research*, under review.

The workflow preprocesses SWOT observations, builds the Random Forest filtering framework, evaluates filter performance, and reproduces all figures, tables, and analyses presented in the manuscript.

---
# Repository Organization

The complete workflow is distributed across complementary resources to ensure long-term preservation, reproducibility, and version control.

| Resource | Description |
|----------|-------------|
| **GitHub repository** | Active development of the workflow, documentation, and version control |
| **Software archive (Zenodo)** | Archived software release associated with this workflow |
| **Processed datasets (Zenodo)** | Processed SWOT observations and reference datasets required to reproduce the analyses DOI 10.5281/zenodo.21074604 |
| **Filter outputs (Zenodo)** | Intermediate Random Forest filtering products used throughout the workflow DOI 10.5281/zenodo.21076058 |
| **Original SWOT products** | Publicly available through CNES Hydroweb.Next and NASA Earthdata |

The GitHub repository hosts the active development of the workflow, whereas archived software releases and processed datasets are preserved in Zenodo to ensure long-term reproducibility. The original SWOT Level-2 products are publicly distributed through CNES Hydroweb.Next and NASA Earthdata.

---

# Workflow Overview

The workflow can be executed either notebook-by-notebook or automatically through the master pipeline.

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
└── 08_Postprocessing_panels_synthesis.ipynb
```

---

# Notebook Description

## 00_Run_Pipeline.ipynb

Master notebook used to execute the complete workflow sequentially.

By default, Notebook 02 is excluded because it requires the original SWOT Level-2 HR PIXC and PIXCVec NetCDF products, which are not redistributed with this repository.

The remaining notebooks reproduce all published analyses directly from the archived processed datasets available through Zenodo.

The pipeline executes notebooks using the local Jupyter `python3` kernel. Ensure that the Pixi environment (or an equivalent environment) is active before execution.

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

This notebook produces the processed SWOT datasets used throughout the remaining workflow.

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

Outputs:

- Filtered pixel datasets
- Reservoir-level plots
- RMSE tables
- Filter diagnostics
- Performance summaries

---

## 08_Postprocessing_panels_synthesis.ipynb

Produces publication-ready synthesis products.

Outputs:

- Manuscript tables
- Supporting Information tables
- Ranking figures
- Figure panels

---

# Recommended Execution

## Complete workflow

```text
01 → 02 → 03 → 04 → 05 → 06 → 07 → 08
```

## Reproducing the manuscript from the archived datasets

```text
04 → 05 → 06 → 07 → 08
```

---

# Vertical Reference System

The workflow preserves both ellipsoidal and geoid-referenced elevations.

All analyses presented in the manuscript use

```python
REFERENCE = "ellipsoid"
```

Geoid-referenced variables are retained for transparency, comparison, and reproducibility.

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
- Supporting Information tables.

The workflow has been successfully validated from a clean repository clone on:

- Windows 11;
- Ubuntu 22.04 LTS;
- HAWK High-Performance Computing (HPC) environment.

Using the Pixi-managed software environment together with the archived Zenodo datasets reproduces the published results without requiring machine-specific path modifications.

For complete installation and execution instructions, see **USER_GUIDE.md**.