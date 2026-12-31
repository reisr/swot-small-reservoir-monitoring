# Assessment and Improvement of SWOT Water-Level Products for Very Small Reservoirs: Use Case in Semiarid Brazil

[Published article](https://doi.org/10.3390/rs0004722203) · [Software v1.0.0](https://doi.org/10.5281/zenodo.21280166) · [Processed datasets](https://doi.org/10.5281/zenodo.21074604) · [Filter outputs](https://doi.org/10.5281/zenodo.21076058)

## Overview

This repository contains the source code, notebooks, figures, and tables from the original study workflow. Large datasets are archived separately on Zenodo.

The study evaluates the performance of SWOT pixel cloud observations over very small reservoirs in Northeast Brazil and proposes a Random Forest-guided filtering framework to improve water surface elevation (WSE) retrievals.

The methodological development is based on eight monitored reservoirs located in the semiarid region of Ceará State, Brazil, combining:

- SWOT L2_HR PIXC observations
- PIXCVec products
- LakeSP products
- Dynamic field-derived inundation masks
- In situ water-level measurements

The workflow investigates the physical drivers of SWOT WSE uncertainty and translates them into operational filtering strategies for small-reservoir monitoring.

An additional independent evaluation applies the selected filtering strategy without retraining or threshold recalibration to 13 reservoirs in Ceará and Pernambuco, outside the development dataset. In this evaluation, reservoir polygons from the SWOT Prior Lake Database (PLD) are used to identify PIXC observations, and temporal coverage is compared with the standard LakeSP product. Local water-level records are used as independent relative WSE references where available.

Governo reservoir, which belongs to the original development dataset, is additionally processed using the PLD-based independent-test implementation and retained as a development control. Because high-quality field WSE observations are available for this reservoir, the PLD-based and original dynamic-mask series can also be directly evaluated against the same field reference using the accuracy metrics adopted in the development analysis.

---

## Study area

### Development dataset

The eight development reservoirs are in the Crateús region of Ceará, Brazil. The table follows [Table 1 of the published article](https://www.mdpi.com/2072-4292/19/1/121) in order of increasing maximum monitored surface area.

| **Reservoir** | **Reservoir ID** | **Longitude** | **Latitude** | **Amin (km²)** | **Amax (km²)** | **SWOT Pass Tile** |
| ------------- | ---------------- | ------------- | ------------ | -------------- | -------------- | ------------------ |
| Deserto | 6320023772 | -40.633 | -5.249 | 0.04 | 0.06 | 20_164L |
| Convento | 6320024182 | -40.713 | -5.265 | 0.08 | 0.11 | 20_164L |
| Violete | 6330149942 | -40.662 | -4.707 | 0.12 | 0.12 | 20_163L |
| Carrapateira | 6320022862 | -40.841 | -5.331 | 0.26 | 0.31 | 20_164L |
| Governo | 6320027232 | -40.685 | -5.179 | 0.22 | 0.40 | 20_164L |
| Marcelo Prefeito | 6320024622 | -40.502 | -5.297 | 0.43 | 0.46 | 20_164L |
| Várzea do Morro | 6320019482 | -40.736 | -5.554 | 0.88 | 1.04 | 20_164L |
| Palmares | 6320029102 | -40.646 | -5.039 | 0.97 | 1.87 | 20_163L |

### Independent evaluation

The independent evaluation includes 13 reservoirs in Ceará (CE) and Pernambuco (PE), spanning a broad range of reservoir sizes:

| **State** | **Reservoir**   | **Reservoir ID** | **Area (km²)** |
| --------- | --------------- | ---------------- | -------------- |
| CE        | Igrejinha       | 6320023972       | 0.1536         |
| CE        | Trapiazinho     | 6320023642       | 0.3144         |
| CE        | Batalhão        | 6320026002       | 0.9384         |
| CE        | São José III    | 6320031632       | 2.5079         |
| CE        | Sucesso         | 6320030412       | 3.5930         |
| CE        | Realejo         | 6320024872       | 4.8600         |
| CE        | Carnaubal       | 6320024492       | 11.2237        |
| CE        | Flor do Campo   | 6320019522       | 18.7509        |
| PE        | Açude do Trecho | 6340027682       | 0.0500         |
| PE        | Santa Rita      | 6340027322       | 0.1300         |
| PE        | Cacimba         | 6340027692       | 0.2200         |
| PE        | Saco II         | 6340027763       | 3.3500         |
| PE        | Algodões        | 6340031992       | 4.4100         |

Governo (`6320027232`) is additionally processed with the independent-test implementation as a **development control**. This provides a direct comparison between the original dynamic-mask workflow and the PLD-based implementation using the same reservoir, SWOT observations, filtering strategy, and field WSE reference.

---

## Repository structure

```
swot-small-reservoir-monitoring/
├── code/
│   └── notebooks_original/
├── data_processed/
│   ├── field_reference/
│   ├── gis/
│   ├── independent_test/
│   │   ├── lakesp/
│   │   ├── processed/
│   │   └── reference_wse/
│   └── swot/
├── results/
│   ├── filter_outputs/
│   ├── figures/
│   ├── tables/
│   └── independent_test/
│       ├── figures/
│       └── tables/
├── pixi.toml
├── pixi.lock
├── README.md
└── USER_GUIDE.md

```

The directories `data_processed/` and `results/filter_outputs/` are shown as they appear after extraction. Both are distributed separately through [Zenodo](#data-availability) and are excluded from Git.

### code/

Contains the core notebooks for SWOT preprocessing, Random Forest training, filtering experiments, independent evaluation, and generation of figures and tables.

### data_processed/

Contains processed datasets used throughout the workflow.

The independent evaluation uses:

```
data_processed/independent_test/
├── lakesp/
├── processed/
└── reference_wse/

```

where:

- `lakesp/` contains LakeSP observations used for product comparison;
- `reference_wse/` contains local-agency water-level time series used as independent relative WSE references where available;
- `processed/` contains PIXC observations selected using PLD reservoir polygons and the resulting cycle-level WSE time series.

### results/

Contains figures and tables from the original development and independent-evaluation workflows.

Outputs from the independent evaluation are organized separately under:

```
results/independent_test/
├── figures/
└── tables/

```

Intermediate filter outputs from the methodological development are distributed separately through Zenodo.

---

## Workflow

The workflow is organized into nine main notebooks:

| **Notebook** | **Description**                                                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------------------------------ |
| 01           | Field reference dataset preparation and visualization                                                                    |
| 02           | SWOT NetCDF processing and conversion to CSV                                                                             |
| 03           | Application of dynamic inundation masks                                                                                  |
| 04           | Random Forest training dataset construction                                                                              |
| 05           | Random Forest training, feature importance, and threshold extraction                                                     |
| 06           | Exploratory analysis of predictors and filtering performance                                                             |
| 07           | Application of RF-based filters and generation of time-series products                                                   |
| 08           | Post-processing, ranking analysis, manuscript figures, and tables                                                        |
| 09           | Application of the selected filter to independent reservoirs and evaluation against LakeSP and local water-level records |

The master notebook `00_Run_Pipeline.ipynb` runs the core development workflow. It skips Notebook 02 by default because that step requires the original SWOT PIXC and PIXCVec NetCDF files.

Notebook `09_Apply_RF_Filter_Independent_Test.ipynb` performs the independent evaluation separately from the model-development workflow. The selected filter and thresholds are reused without Random Forest retraining or recalibration.

For the independent test, the main PIXC processing sequence is:

```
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

LakeSP observations are processed independently using their product-level quality information and are not subjected to the PIXC temporal IQR filter.

For reservoirs with local-agency water-level records, Notebook 09 evaluates how well each SWOT product reproduces water-level variations. See [Vertical reference system](#vertical-reference-system) for the offset correction.

Governo is treated separately as a development control. Because its field WSE is available in the same vertical reference used in the development workflow, the PLD-based and original dynamic-mask PIXC Filtered series can be directly compared with the field reference. Their performance is evaluated using the same accuracy metrics adopted in the development analysis, including Sigma68 and RMSE, together with temporal observation coverage.

---

## Vertical reference system

Both geoid-based and ellipsoid-based water surface elevations are stored in the processed datasets.

The published analyses use the following setting for SWOT elevations.

```
REFERENCE = "ellipsoid"

```

The geoid-based variables are retained for transparency and reproducibility.

Where local water levels and SWOT elevations do not share a common vertical datum, Notebook 09 computes residuals as SWOT WSE minus the local reference. For each reservoir and each product (PIXC Filtered or LakeSP), it subtracts the median of the paired residuals before computing the 68th percentile of absolute residuals and the root mean square error (RMSE). Both relative metrics are expressed in meters.

Governo is an exception because the original field reference used during model development is available in the common vertical reference system, allowing direct absolute WSE error assessment of both processing approaches.

---

## Results included in this repository

The repository includes:

- Development figures (`figure_*`)
- Supporting-information figures (`figure_si_*`)
- Development tables (`table_*`)
- Supporting-information tables (`table_si_*`)
- Independent-test WSE figures (`results/independent_test/figures/`)
- Independent-test inventory and temporal-coverage tables (`results/independent_test/tables/`)

The independent-test results include reservoir-level WSE time series and multi-reservoir comparison panels, together with tables documenting reservoir characteristics, temporal observation coverage, and relative WSE performance of PIXC Filtered and LakeSP where local reference data are available.

The development-control analysis for Governo additionally compares the PLD-based and original dynamic-mask PIXC Filtered series against the same field reference, allowing direct evaluation of accuracy and temporal coverage under both spatial-selection approaches.

These files allow users to inspect the core results without rerunning the workflow.

---

## Reproducibility

The original workflow is archived as [version 1.0.0](https://doi.org/10.5281/zenodo.21280166). See [USER_GUIDE.md](USER_GUIDE.md) for installation and execution instructions.

The recommended workflow is:

1. Clone this repository.
2. Recreate the computational environment using the provided `pixi.toml` and `pixi.lock` files (`pixi install`).
3. Download `processed_datasets.zip` and `filter_outputs.zip` from the [Zenodo records below](#data-availability).
4. Extract the datasets into the repository root.
5. Run `00_Run_Pipeline.ipynb` to reproduce the core development workflow.
6. Run `09_Apply_RF_Filter_Independent_Test.ipynb` to reproduce the independent evaluation.

To start from the archived, masked development datasets, run Notebooks 04 through 08 in sequence. To regenerate the development datasets from the original SWOT products, run Notebooks 01 through 08, including Notebook 02.

Notebook 09 can use the archived independent-evaluation products for downstream analyses. Repeating the PLD-based spatial selection requires the original PIXC files. Obtain the original SWOT Level-2 products separately from CNES Hydroweb.Next or NASA Earthdata.

---

## Intermediate outputs

Intermediate outputs generated during the evaluation of the Random Forest filtering strategies are distributed separately through Zenodo.

These products correspond to:

```
results/filter_outputs/

```

and include pixel-level filtering products, diagnostic analyses, ranking outputs, and time-series products generated throughout the filtering workflow. They can be fully regenerated using:

```
07_Apply_RF_Filters_and_Build_TimeSeries.ipynb
08_Postprocessing_panels_synthesis.ipynb

```

The independent-test intermediate products are stored under:

```
data_processed/independent_test/processed/

```

and are generated by:

```
09_Apply_RF_Filter_Independent_Test.ipynb

```

---

## Data availability

The two data archives are available on Zenodo.

- [Processed datasets](https://doi.org/10.5281/zenodo.21074604) (`processed_datasets.zip`, 3.6 GB)
- [Intermediate filter outputs](https://doi.org/10.5281/zenodo.21076058) (`filter_outputs.zip`, 5.2 GB)

The processed-data archive contains the datasets required by the core workflow together with the independent-test inputs and processed products organized under:

```
data_processed/independent_test/

```

The intermediate-filter-output archive contains the products generated during the development and evaluation of the Random Forest-guided filtering strategies.

These archived datasets reproduce the repository structure and can be extracted directly into the repository root.

---

## Software environment

The computational environment is defined by the `pixi.toml` and `pixi.lock` files included in this repository.

These files allow reconstruction of the software environment used to generate the reported results.

---

## License

The source code is distributed under the [MIT License](LICENSE).

The archived datasets are distributed under the [Creative Commons Attribution 4.0 International (CC BY 4.0) license](https://creativecommons.org/licenses/by/4.0/).

---

## Version, archived release, and citation

**Software archive:** [SWOT Small Reservoir Monitoring Workflow: Code, v1.0.0](https://doi.org/10.5281/zenodo.21280166).

**Version scope:** Version 1.0.0 contains the original workflow (Notebooks 00–09). The additional sensitivity analyses reported in Supplementary Tables S4, S5, and S7 cover the training–test partition, the pixel-level error threshold, and the weights used to rank filtering strategies. The notebook for these analyses and the revised plotting routines are planned for version 1.1.0. Figure layouts in version 1.0.0 may differ from those in the published article.

If you use this workflow, please cite the article and the specific software and dataset versions you used.

Oliveira, R. R. A., Gosset, M., & Martins, E. S. R. (2027). Assessment and Improvement of SWOT Water-Level Products for Very Small Reservoirs: Use Case in Semiarid Brazil. *Remote Sensing, 19*(1), 121. https://doi.org/10.3390/rs0004722203

Last updated: December 31, 2026.

We welcome feedback, questions, and suggestions. Please contact Rafael Oliveira ([reis.rafaeu@gmail.com](mailto:reis.rafaeu@gmail.com)) and Marielle Gosset ([marielle.gosset@ird.fr](mailto:marielle.gosset@ird.fr)).
