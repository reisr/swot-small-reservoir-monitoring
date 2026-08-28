# Random Forest–Guided Filtering of SWOT Pixel Cloud Data for Monitoring Very Small Reservoirs in Semiarid Brazil

## Overview

This repository contains the source code, reproducible workflow, manuscript figures, and tables used in the study.
The repository is organized to provide a lightweight and reproducible workflow, while large datasets are archived separately through Zenodo.

The study evaluates the performance of SWOT pixel cloud observations over very small reservoirs in Northeast Brazil and proposes a Random Forest-guided filtering framework to improve water surface elevation (WSE) retrievals.

The methodological development is based on eight monitored reservoirs located in the semi-arid region of Ceará State, Brazil, combining:

* SWOT L2_HR PIXC observations
* PIXCVec products
* LakeSP products
* Dynamic field-derived inundation masks
* In situ water-level measurements

The workflow investigates the physical drivers of SWOT WSE uncertainty and translates them into operational filtering strategies for small-reservoir monitoring.

An additional independent evaluation applies the selected filtering strategy without retraining or threshold recalibration to 13 reservoirs in Ceará and Pernambuco, outside the development dataset. In this evaluation, reservoir polygons from the SWOT Prior Lake Database (PLD) are used to identify PIXC observations, and temporal coverage is compared with the standard LakeSP product. Local water-level records are used as independent relative WSE references where available.

Governo reservoir, which belongs to the original development dataset, is additionally processed using the PLD-based independent-test implementation and retained as a development control. Because high-quality field WSE observations are available for this reservoir, the PLD-based and original dynamic-mask series can also be directly evaluated against the same field reference using the accuracy metrics adopted in the development analysis.

---

## Study area

### Development dataset

The methodological development includes eight reservoirs located in the Crateús region, Ceará, Brazil:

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

### Independent evaluation

The independent evaluation includes 13 reservoirs in Ceará (CE) and Pernambuco (PE), spanning a broad range of reservoir sizes:

| State | Reservoir       | Reservoir ID | Area (km²) |
| ----- | --------------- | ------------ | ---------: |
| CE    | Igrejinha       | 6320023972   |     0.1536 |
| CE    | Trapiazinho     | 6320023642   |     0.3144 |
| CE    | Batalhão        | 6320026002   |     0.9384 |
| CE    | São José III    | 6320031632   |     2.5079 |
| CE    | Sucesso         | 6320030412   |     3.5930 |
| CE    | Realejo         | 6320024872   |     4.8600 |
| CE    | Carnaubal       | 6320024492   |    11.2237 |
| CE    | Flor do Campo   | 6320019522   |    18.7509 |
| PE    | Açude do Trecho | 6340027682   |     0.0500 |
| PE    | Santa Rita      | 6340027322   |     0.1300 |
| PE    | Cacimba         | 6340027692   |     0.2200 |
| PE    | Saco II         | 6340027763   |     3.3500 |
| PE    | Algodões        | 6340031992   |     4.4100 |

Governo (`6320027232`) is additionally processed with the independent-test implementation as a **development control**. This provides a direct comparison between the original dynamic-mask workflow and the PLD-based implementation using the same reservoir, SWOT observations, filtering strategy, and field WSE reference.

---

## Repository structure

```text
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

Large processed datasets are distributed separately through Zenodo (see Data availability). The `data_processed/` directory is not tracked by Git and is restored from the archived datasets or generated by the processing workflow.

### code/

Contains the complete processing workflow, including SWOT preprocessing, Random Forest training, filtering experiments, independent evaluation, and generation of manuscript figures and tables.

### data_processed/

Contains processed datasets used throughout the workflow.

The independent evaluation uses:

```text
data_processed/independent_test/
├── lakesp/
├── processed/
└── reference_wse/
```

where:

* `lakesp/` contains LakeSP observations used for product comparison;
* `reference_wse/` contains local-agency water-level time series used as independent relative WSE references where available;
* `processed/` contains PIXC observations selected using PLD reservoir polygons and the resulting cycle-level WSE time series.

### results/

Contains manuscript figures, supporting-information figures, manuscript tables, and supporting-information tables.

Outputs from the independent evaluation are organized separately under:

```text
results/independent_test/
├── figures/
└── tables/
```

Intermediate filter outputs from the methodological development are distributed separately through Zenodo.

---

## Workflow

The workflow is organized into nine main notebooks:

| Notebook | Description |
| -------- | ----------- |
| 01 | Field reference dataset preparation and visualization |
| 02 | SWOT NetCDF processing and conversion to CSV |
| 03 | Application of dynamic inundation masks |
| 04 | Random Forest training dataset construction |
| 05 | Random Forest training, feature importance, and threshold extraction |
| 06 | Exploratory analysis of predictors and filtering performance |
| 07 | Application of RF-based filters and generation of time-series products |
| 08 | Post-processing, ranking analysis, manuscript figures, and tables |
| 09 | Application of the selected filter to independent reservoirs and evaluation against LakeSP and local water-level records |

The notebook `00_Run_Pipeline.ipynb` provides a high-level execution sequence for the core development workflow.

Notebook `09_Apply_RF_Filter_Independent_Test.ipynb` performs the independent evaluation separately from the model-development workflow. The selected filter and thresholds are reused without Random Forest retraining or recalibration.

For the independent test, the main PIXC processing sequence is:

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

LakeSP observations are processed independently using their product-level quality information and are not subjected to the PIXC temporal IQR filter.

For reservoirs with local-agency WSE records but without a common absolute vertical reference, the local series is used as a relative temporal reference after applying a single constant vertical offset estimated independently from coincident LakeSP observations.

Governo is treated separately as a development control. Because its field WSE is available in the same vertical reference used in the development workflow, the PLD-based and original dynamic-mask PIXC Filtered series can be directly compared with the field reference. Their performance is evaluated using the same accuracy metrics adopted in the development analysis, including Sigma68 and RMSE, together with temporal observation coverage.

---

## Vertical reference system

Both geoid-based and ellipsoid-based water surface elevations are stored in the processed datasets.

The official analyses, figures, tables, and manuscript results use:

```text
REFERENCE = "ellipsoid"
```

The geoid-based variables are retained for transparency and reproducibility.

For reservoirs with local-agency WSE records but without a common absolute vertical reference, relative performance is evaluated by removing a product-specific median offset from the SWOT–reference residuals before computing the relative WSE metrics.

Governo is an exception because the original field reference used during model development is available in the common vertical reference system, allowing direct absolute WSE error assessment of both processing approaches.

---

## Results included in this repository

The repository includes:

* Final manuscript figures (`figure_*`)
* Supporting-information figures (`figure_si_*`)
* Final manuscript tables (`table_*`)
* Supporting-information tables (`table_si_*`)
* Independent-test WSE figures (`results/independent_test/figures/`)
* Independent-test inventory and temporal-coverage tables (`results/independent_test/tables/`)

The independent-test results include reservoir-level WSE time series and multi-reservoir comparison panels, together with tables documenting reservoir characteristics, temporal observation coverage, and relative WSE performance of PIXC Filtered and LakeSP where local reference data are available.

The development-control analysis for Governo additionally compares the PLD-based and original dynamic-mask PIXC Filtered series against the same field reference, allowing direct evaluation of accuracy and temporal coverage under both spatial-selection approaches.

These files allow direct verification of the reported results without rerunning the workflow.

---

## Reproducibility

This repository provides the complete computational workflow used to generate the results presented in the manuscript. All analyses can be reproduced using the notebooks available in this repository together with the archived datasets available through Zenodo.

The recommended workflow is:

1. Clone this repository.
2. Recreate the computational environment using the provided `pixi.toml` and `pixi.lock` files (`pixi install`).
3. Download the archived datasets from Zenodo.
4. Extract the datasets into the repository root.
5. Run `00_Run_Pipeline.ipynb` to reproduce the core development workflow.
6. Run `09_Apply_RF_Filter_Independent_Test.ipynb` to reproduce the independent evaluation.

The archived datasets are distributed separately to keep the GitHub repository lightweight while ensuring full computational reproducibility. The archives preserve the intermediate processing stages of both the development and independent-evaluation workflows, allowing reproduction of the reported results without requiring users to reconstruct all intermediate products from the original SWOT NetCDF archive.

The independent-test datasets are distributed through updated versions of the same Zenodo records used for the development workflow and reproduce the directory structure expected by Notebook 09.

---

## Intermediate outputs

Intermediate outputs generated during the evaluation of the Random Forest filtering strategies are distributed separately through Zenodo.

These products correspond to:

```text
results/filter_outputs/
```

and include pixel-level filtering products, diagnostic analyses, ranking outputs, and time-series products generated throughout the filtering workflow. They can be fully regenerated using:

```text
07_Apply_RF_Filters_and_Build_TimeSeries.ipynb
08_Postprocessing_panels_synthesis.ipynb
```

The independent-test intermediate products are stored under:

```text
data_processed/independent_test/processed/
```

and are generated by:

```text
09_Apply_RF_Filter_Independent_Test.ipynb
```

---

## Data availability

The complete datasets are distributed through two Zenodo records:

- **Processed datasets** (`processed_datasets.zip`)
  DOI: 10.5281/zenodo.21074604

- **Intermediate filter outputs** (`filter_outputs.zip`)
  DOI: 10.5281/zenodo.21076058

Updated versions of these records include the datasets required for the independent evaluation while preserving the repository directory structure.

The processed-data archive contains the datasets required by the core workflow together with the independent-test inputs and processed products organized under:

```text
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

The source code in this repository is distributed under the MIT License.

The archived datasets distributed through Zenodo are released under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

If you use this code or the accompanying datasets in scientific work, please cite the associated manuscript.

---

## Version, archived release, and citation

Last updated: August 28, 2026.
Rafael Reis Alencar Oliveira

If you use this repository, please cite the associated manuscript:

Oliveira, R. R. A.; Gosset, M. & Martins, E. S. R. *Random Forest–Guided Filtering of SWOT Pixel Cloud Data for Monitoring Very Small Reservoirs in Semiarid Brazil.*

We welcome feedback, questions, and suggestions. Please contact Rafael Oliveira (reis.rafaeu@gmail.com) and Marielle Gosset (marielle.gosset@ird.fr).