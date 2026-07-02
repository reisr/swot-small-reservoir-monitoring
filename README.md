# Random Forest–Guided Filtering of SWOT Pixel Cloud Data for Monitoring Very Small Reservoirs in Semiarid Brazil

## Overview

This repository contains the source code, reproducible workflow, manuscript figures, and tables used in the study.
The repository is organized to provide a lightweight and reproducible workflow, while large datasets are archived separately through Zenodo.

The study evaluates the performance of SWOT pixel cloud observations over very small reservoirs in Northeast Brazil and proposes a Random Forest-guided filtering framework to improve water surface elevation (WSE) retrievals.

The analysis is based on eight monitored reservoirs located in the semi-arid region of Ceará State, Brazil, combining:

* SWOT L2_HR PIXC observations
* PIXCVec products
* LakeSP products
* Dynamic field-derived inundation masks
* In situ water-level measurements

The workflow investigates the physical drivers of SWOT WSE uncertainty and translates them into operational filtering strategies for small-reservoir monitoring.

---

## Study area

The analysis includes eight reservoirs located in the Crateús region, Ceará, Brazil:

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

## Repository structure

```text
swot-small-reservoir-monitoring/
├── code/
├── results/
│   ├── figures/
│   └── tables/
├── pixi.toml
├── pixi.lock
└── README.md
```
Large processed datasets are distributed separately through Zenodo (see Data availability).

### code/

Contains the complete processing workflow, including SWOT preprocessing, Random Forest training, filtering experiments, and generation of manuscript figures and tables.

### results/

Contains manuscript figures, supporting-information figures, manuscript tables, and supporting-information tables. Intermediate filter outputs are distributed separately through Zenodo.

---

## Workflow

The workflow is organized into eight notebooks:

| Notebook | Description                                                            |
| -------- | ---------------------------------------------------------------------- |
| 01       | Field reference dataset preparation and visualization                  |
| 02       | SWOT NetCDF processing and conversion to CSV                           |
| 03       | Application of dynamic inundation masks                                |
| 04       | Random Forest training dataset construction                            |
| 05       | Random Forest training, feature importance, and threshold extraction   |
| 06       | Exploratory analysis of predictors and filtering performance           |
| 07       | Application of RF-based filters and generation of time-series products |
| 08       | Post-processing, ranking analysis, manuscript figures, and tables      |

The notebook `00_Run_Pipeline.ipynb` provides a high-level execution sequence for the complete workflow.

---

## Vertical reference system

Both geoid-based and ellipsoid-based water surface elevations are stored in the processed datasets.

The official analyses, figures, tables, and manuscript results use:

```text
REFERENCE = "ellipsoid"
```

The geoid-based variables are retained for transparency and reproducibility.

---

## Results included in this repository

The repository includes:

* Final manuscript figures (`figure_*`)
* Supporting-information figures (`figure_si_*`)
* Final manuscript tables (`table_*`)
* Supporting-information tables (`table_si_*`)

These files allow direct verification of the published results without rerunning the workflow.

---

## Reproducibility

This repository provides the complete computational workflow used to generate the results presented in the manuscript. All analyses can be reproduced using the notebooks available in this repository together with the archived datasets available through Zenodo.

The recommended workflow is:

1. Clone this repository.
2. Recreate the computational environment using the provided `pixi.toml` and `pixi.lock` files (`pixi install`).
3. Download the archived datasets from Zenodo.
4. Extract the datasets into the repository root.
5. Run `00_Run_Pipeline.ipynb`.

The archived datasets are distributed separately to keep the GitHub repository lightweight while ensuring full computational reproducibility. The archived preserve the intermediate processing stages of the workflow, allowing complete reproduction of the manuscript results without requiring access to the original SWOT NetCDF products.

---

## Intermediate outputs

Intermediate outputs generated during the evaluation of the Random Forest filtering strategies are distributed separately through Zenodo.

These products correspond to:

These products correspond to:

```text
results/filter_outputs/
```

and include pixel-level filtering products, diagnostic analyses, ranking outputs, and time-series products generated throughout the filtering workflow and can be fully regenerated using:

```text
07_Apply_RF_Filters_and_Build_TimeSeries.ipynb
08_Postprocessing_panels_synthesis.ipynb
```

## Data availability

The complete datasets are distributed through two Zenodo records:

- **Processed datasets** (`processed_datasets.zip`)  
  DOI: 10.5281/zenodo.21074604

- **Intermediate filter outputs** (`filter_outputs.zip`)  
  DOI: 10.5281/zenodo.21076058

These archived datasets reproduce the original repository structure and can be extracted directly into the repository root.

## Software environment

The computational environment is defined by the pixi.toml and pixi.lock files included in this repository.

These files allow reconstruction of the software environment used to generate the published results.

## License

The source code in this repository is distributed under the MIT License.

The archived datasets distributed through Zenodo are released under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

If you use this code or the accompanying datasets in scientific work, please cite the associated manuscript.

---

## Version, archived release, and citation

Last updated: July 01, 2026.
Rafael Reis Alencar Oliveira

If you use this repository, please cite the associated manuscript:

Oliveira, R. R. A.; Gosset, M. & Martins, E. S. R. Random Forest–Guided Filtering of SWOT Pixel Cloud Data for Monitoring Very Small Reservoirs in Semiarid Brazil. *Water Resources Research*, under review.

We welcome feedback, questions, and suggestions. Please contact Rafael Oliveira (reis.rafaeu@gmail.com) and Marielle Gosset (marielle.gosset@ird.fr).