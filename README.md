# Random Forest–Guided Filtering of SWOT Pixel Cloud Data for Monitoring Very Small Reservoirs in Semiarid Brazil

## Overview

This repository contains the code, processed datasets, figures, and tables used in the study.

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
RF_paper_github/
├── code/
├── data_processed/
├── results/
└── README.md
```

### code/

Contains the complete processing workflow, including SWOT preprocessing, Random Forest training, filtering experiments, and generation of manuscript figures and tables.

### data_processed/

Contains processed field-reference datasets, SWOT-derived products, metadata, and Random Forest training datasets.

### results/

Contains manuscript figures, supporting-information figures, manuscript tables, and supporting-information tables.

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

All figures and tables can be regenerated using the notebooks and processed datasets provided in this repository.

The workflow was designed to produce identical results when executed using the supplied processed inputs.

---

## Intermediate outputs

Intermediate products generated during the evaluation of all Random Forest filtering strategies are not distributed through this repository because of their size (approximately 16 GB).

These outputs include:

```text
results/filter_outputs/
```

and can be fully regenerated using:

```text
07_Apply_RF_Filters_and_Build_TimeSeries.ipynb
08_Postprocessing_panels_synthesis.ipynb
```

A compressed archive containing the complete intermediate outputs may be distributed separately if required.

---

## Version, archived release, and citation

Last updated: July 01, 20266.
Reis Alencar Oliveira

If you use this repository, please cite:

Reis Alencar Oliveira, Gosset, M. & Rodrigues Martins, E. S.cRandom Forest–Guided Filtering of SWOT Pixel Cloud Data for Monitoring Very Small Reservoirs in Semiarid Brazil. *Water Resources Research*, in review.

We welcome feedback, questions, and suggestions. Please contact Rafael Oliveira (reis.rafaeu@gmail.com) and Marielle Gosset (marielle.gosset@ird.fr).