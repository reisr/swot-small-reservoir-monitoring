# User Guide — SWOT Small Reservoir Monitoring Workflow

[Published article](https://doi.org/10.3390/rs0004722203) · [Software v1.0.0](https://doi.org/10.5281/zenodo.21280166) · [Processed datasets](https://doi.org/10.5281/zenodo.21074604) · [Filter outputs](https://doi.org/10.5281/zenodo.21076058)

This guide covers the original workflow for *Assessment and Improvement of SWOT Water-Level Products for Very Small Reservoirs: Use Case in Semiarid Brazil*.

**Version scope.** Version 1.0.0 includes Notebooks 00–09. The sensitivity analyses in Supplementary Tables S4, S5, and S7 and the revised plotting routines are planned for version 1.1.0. Some figure layouts differ from those in the published article.

For the shortest route from the archived masked datasets, complete Sections 2–6 and run Notebooks 04–08 in order. Run Notebook 09 separately for the independent evaluation (Section 8).

---

## 1. Repository Overview

The project uses four complementary resources.

| Component | Description |
|-----------|-------------|
| GitHub repository or Zenodo software archive | Source code, notebooks, documentation, and workflow |
| Zenodo – Processed datasets | Input and processed datasets required to reproduce the analyses, including the independent evaluation |
| Zenodo – Filter outputs | Intermediate Random Forest outputs used throughout the development workflow |
| CNES Hydroweb.Next / NASA Earthdata | Original SWOT products (required only to regenerate the NetCDF preprocessing stages or the PLD-based PIXC spatial selection in Notebook 09) |

The methodological development is based on eight monitored reservoirs in Ceará, Brazil. A separate independent evaluation applies the selected filtering strategy, without Random Forest retraining or threshold recalibration, to 13 additional reservoirs in Ceará and Pernambuco using SWOT Prior Lake Database (PLD) polygons for PIXC spatial selection.

Governo reservoir, which belongs to the original development dataset, is additionally processed by the PLD-based implementation as a development control. Because field WSE is available for Governo in the same vertical reference used during development, the original dynamic-mask and PLD-based filtered time series can be directly compared using the same accuracy metrics.

---

## 2. System Requirements

The core development workflow was tested on the following systems.

- Windows 11
- Ubuntu 22.04 LTS
- Linux HPC environment (HAWK)

**Requirements**

- Git for cloning the repository, or a ZIP extractor for the archived software
- Pixi package manager
- Internet connection
- Disk space for both downloads (8.8 GB combined), the extracted data (approximately 30 GB), the Pixi environment, and new outputs. Allow at least 45 GB as a planning estimate, with additional space for raw SWOT files or repeated runs.

> **Note**
>
> A standalone Python installation is **not required**, since Pixi automatically creates and manages the complete software environment.

---

## 3. Clone the Repository

Choose one of the two Git commands below. Alternatively, download `RF_paper_github.zip` from [Zenodo v1.0.0](https://doi.org/10.5281/zenodo.21280166) and extract it. Use the directory containing `pixi.toml` and `pixi.lock` as the repository root throughout this guide.

### HTTPS

```bash
git clone https://github.com/reisr/swot-small-reservoir-monitoring.git
```

### SSH

```bash
git clone git@github.com:reisr/swot-small-reservoir-monitoring.git
```

If Git reports `Permission denied (publickey)`, configure your GitHub SSH key or use HTTPS.

---

## 4. Install Pixi

Follow the [official Pixi installation instructions](https://pixi.sh/latest/) for your operating system.

On Linux, you can also run the following command.

```bash
curl -fsSL https://pixi.sh/install.sh | sh
```

Check the installed version with this command.

```bash
pixi --version
```

---

## 5. Create the Software Environment

Open a terminal in the repository root. If you just cloned the repository, run `cd swot-small-reservoir-monitoring`. For the Zenodo ZIP, open the extracted `RF_paper_github` directory containing `pixi.toml`. Then run

```bash
pixi install
```

Check the environment with this command.

```bash
pixi info
```

---

## 6. Download the Archived Datasets

Download both archives and extract them directly into the repository root. Preserve the directory structure and avoid creating an extra folder named after each ZIP file.

| Zenodo download | Size | Expected directory after extraction |
|---|---:|---|
| [`processed_datasets.zip`](https://doi.org/10.5281/zenodo.21074604) | 3.6 GB | `data_processed/` |
| [`filter_outputs.zip`](https://doi.org/10.5281/zenodo.21076058) | 5.2 GB | `results/filter_outputs/` |

The first archive includes the processed inputs for the independent evaluation. The second includes the original Governo time series used as a control in Notebook 09.

Check the extracted folders against this layout. The root folder name depends on how you obtained the software.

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
│   ├── filter_outputs/
│   ├── figures/
│   ├── tables/
│   └── independent_test/
│       ├── figures/
│       └── tables/
├── README.md
├── USER_GUIDE.md
├── pixi.toml
└── pixi.lock
```

---

## 7. Repository Structure

| Directory | Description |
|-----------|-------------|
| `code/` | Processing notebooks and source code |
| `data_processed/field_reference/` | Field reference datasets used in the methodological development |
| `data_processed/gis/` | Geographic reference data used by the workflow |
| `data_processed/swot/` | Processed SWOT datasets used by the development workflow |
| `data_processed/independent_test/` | Inputs and processed datasets used by the independent evaluation |
| `results/filter_outputs/` | Intermediate outputs for the 18 filtering strategies, including time-series audits |
| `results/figures/` | Main and supporting figures from the development analysis |
| `results/tables/` | Main and supporting tables from the development analysis |
| `results/independent_test/` | Figures and tables generated by the independent evaluation |
| `README.md` | Repository overview, workflow summary, and data availability |
| `USER_GUIDE.md` | Detailed instructions for reproducing the workflow |

Check the layout of the independent evaluation inputs.

```text
data_processed/independent_test/
├── lakesp/
├── processed/
└── reference_wse/
```

**Directory contents**

- `lakesp/` contains LakeSP observations used for product comparison
- `reference_wse/` contains local-agency WSE time series used as independent relative references where available
- `processed/` contains the PLD-selected PIXC dataset and cycle-level WSE products generated by Notebook 09.

---

## 8. Running the Workflow

Open the notebooks in Jupyter using the Pixi environment. If you use JupyterLab and it is installed in that environment, start it from the repository root with `pixi run jupyter lab`.

Use `REFERENCE = "ellipsoid"` wherever the vertical reference is configurable to reproduce the study. The processed development data also retain geoid-referenced values. Keep a separate copy of any outputs you want to preserve before rerunning a notebook that writes to the same paths.

### Option A — Execute the Core Development Workflow

Open the master notebook in Jupyter.

```text
code/notebooks_original/00_Run_Pipeline.ipynb
```

Execute all cells.

The pipeline runs Notebooks 01, 03, 04, 05, 06, 07, and 08 in sequence.

#### Why is Notebook 02 skipped?

Notebook 02 requires the original SWOT Level-2 HR PIXC and PIXCVec NetCDF products.

Since these products are **not redistributed** with the GitHub repository, Notebook 02 is excluded from the default execution sequence. The processed datasets required by the downstream notebooks are restored from the Zenodo archive.

#### Independent evaluation

Run the independent evaluation separately using this notebook.

```text
code/notebooks_original/09_Apply_RF_Filter_Independent_Test.ipynb
```

Notebook 09 applies the selected strategy (`F12_G4`) to 13 independent reservoirs without retraining the Random Forest or recalibrating its thresholds. Governo serves as a separate development control.

**Using archived pixels.** Check that `data_processed/independent_test/processed/pixc_pld_filtered.csv` exists. This checkpoint contains pixels selected by PLD polygons. The RF-guided filtering step follows spatial selection.

If your copy validates the PLD before reading the checkpoint and the local PLD file is unavailable, use the following shortcut in a working copy of Notebook 09.

1. Run the configuration and independent reservoir inventory cells.
2. Skip the PLD validation, PIXC discovery helpers, and spatial extraction cells. Run this cell instead.

   ```python
   PIXC_CHECKPOINT = processed_output_root / "pixc_pld_filtered.csv"
   pixc = pd.read_csv(PIXC_CHECKPOINT)
   ```

3. Resume at **Build PIXC WSE variables and uncertainty** and run the remaining cells in order. This route bypasses geometry validation and spatial selection. Use Section 9 to repeat those steps from source data.

**Processing sequence.** The notebook applies the frozen filter, screens pixels within each pass (P10–P90 and ±2σ), calculates weighted cycle-level water surface elevation (WSE), applies temporal IQR filtering, and evaluates coverage.

LakeSP is evaluated independently and is not subjected to the PIXC temporal IQR filter.

Where the local reference and SWOT use different vertical datums, Notebook 09 computes SWOT WSE minus the local reference for each matched observation. For each reservoir and product, it subtracts the median of the paired residuals before calculating the 68th percentile of absolute residuals and the root mean square error (RMSE). Both relative metrics are expressed in meters.

Governo is additionally processed as a development control. Its PLD-based filtered WSE and the original dynamic-mask filtered WSE are compared directly against the same field reference using the accuracy metrics adopted in the development workflow, including Sigma68 and RMSE.

---

### Option B — Execute Individual Notebooks

Run individual notebooks once their inputs are available. Choose the sequence that matches your starting point.

| Starting point | Sequence |
|---|---|
| Archived masked development data | 04 → 05 → 06 → 07 → 08 |
| Original development NetCDF files and field inputs | 01 → 02 → 03 → 04 → 05 → 06 → 07 → 08 |
| Archived independent pixels, filter dictionary, and control outputs | 09, following the checkpoint instructions above |

The table summarizes the role of each notebook.

| Notebook | Description |
|----------|-------------|
| 01 | Field reference dataset preparation and visualization |
| 02 | SWOT NetCDF processing and conversion to CSV |
| 03 | Application of dynamic inundation masks |
| 04 | Random Forest training dataset construction |
| 05 | Random Forest training, feature importance, and threshold extraction |
| 06 | Exploratory analysis of predictors and filtering performance |
| 07 | Application of RF-based filters and generation of time-series products |
| 08 | Post-processing, ranking analysis, manuscript figures, and tables |
| 09 | Application of the selected filter to independent reservoirs and evaluation against LakeSP and local water-level records |

---

## 9. Reprocessing the Original SWOT Products (Optional)

Use `02_Process_NetCDF_to_CSV_PIXC_PIXCVec_Merge_BBXClip.ipynb` to regenerate the development inputs from the original SWOT Level-2 HR PIXC and PIXCVec NetCDF products.

Follow these steps to process the original files.

1. Download the original SWOT Level-2 HR PIXC and PIXCVec NetCDF products from CNES Hydroweb.Next or NASA Earthdata.
2. Update the corresponding input paths.
3. Execute Notebook 02, then Notebook 03 to apply the dynamic masks.

This preprocessing step is **optional** and is **not required** to reproduce the development results when the processed Zenodo datasets are restored.

Notebook 09 also requires access to the original SWOT PIXC products when the user wishes to reproduce the PLD-based spatial selection step from source data. These original SWOT products are not redistributed through this repository or Zenodo and must be obtained separately from CNES Hydroweb.Next or NASA Earthdata.

To repeat spatial selection in Notebook 09, set `PLD_PATH` to your local PLD database and `PIXC_INPUT_DIRS` to the source directories for Ceará and Pernambuco. In a separate working copy, move any existing `pixc_pld_filtered.csv` outside the processed directory before running the extraction cell. Otherwise, the notebook reuses the checkpoint.

---

## 10. Expected Outputs

The core development workflow writes outputs to these directories.

```text
results/
├── filter_outputs/
├── figures/
└── tables/
```

Notebook 09 reads or creates the spatial checkpoint and writes the cycle-level WSE file.

```text
data_processed/independent_test/processed/
├── pixc_pld_filtered.csv
└── pixc_wse_cycle.csv
```

It also writes figures and tables to the following directories.

```text
results/independent_test/
├── figures/
└── tables/
```

The independent-test figures include individual reservoir WSE time series and a multi-reservoir comparison panel.

The independent evaluation produces four types of tables.

- reservoir characteristics and data availability
- temporal observation coverage for PIXC Filtered and LakeSP
- relative WSE performance where local reference data are available
- development-control accuracy outputs for Governo.


The automated workflow saves copies of the executed notebooks in this directory.

```text
code/notebooks_executed/
```

---

## 11. Execution Summary

1. Clone the GitHub repository or extract the Zenodo software archive.
2. Install Pixi and run `pixi install` in the directory containing `pixi.toml`.
3. Extract both data archives into that directory.
4. Run Notebook 00 for the core workflow or Notebooks 04–08 for the masked-data route.
5. Run Notebook 09 separately using the instructions in Section 8.
6. Check the output directories listed in Section 10.

---

## 12. Troubleshooting

### Pixi not found

If the terminal reports `pixi: command not found`, check the installation in Section 4 and reopen the terminal.

---

### Missing datasets

If notebooks cannot locate `data_processed/`, check the following items.

- `processed_datasets.zip` was downloaded
- the archive was extracted directly into the repository root
- extraction did not create an unnecessary additional top-level directory.

For Notebook 09, check that `data_processed/independent_test/` contains the three directories listed in Section 7.

---

### SSH authentication

If Git reports `Permission denied (publickey)`, configure your SSH key in GitHub or clone using HTTPS.

---

### Notebook 02

Check that the original SWOT NetCDF products are available and the configured paths point to them.

---

### Notebook 09

If Notebook 09 fails, check the following items.

- The independent-test processed datasets were restored from the Zenodo archive.
- `results/tables/table_si_filters_dictionary_RF_FULL_PERMUTATION_accept30cm_bal_perm.csv` is present for the selected filter (see Notebook 07).
- The Governo control audit is available under `results/filter_outputs/SWOT_verD_F12_G4_water_near_water_interfer_noise_25th/timeseries_audit/`.
- If PLD validation fails, check `PLD_PATH` and the lake identifiers or use the archived checkpoint route in Section 8.
- The LakeSP and local-reference files are available under `data_processed/independent_test/`.
- If reproducing the PIXC spatial-selection step from source data, the original SWOT PIXC products have been downloaded separately and the corresponding input paths have been updated.

Notebook 09 intentionally reuses the selected filter and thresholds from the development workflow. These parameters should not be recalibrated using the independent-test reservoirs.

---

### Jupyter kernel

The workflow executes notebooks using the local `python3` Jupyter kernel.

Ensure that the Pixi-managed environment is active before executing the workflow.

---

### Repository paths

The notebooks automatically detect the repository root by locating `pixi.toml`.

Repository-relative datasets and outputs therefore do not require machine-specific path modifications.

Paths to original external SWOT NetCDF archives may require local configuration when the optional raw-data preprocessing stages are executed.

---

## 13. Reproducibility Statement

The authors tested the core development workflow from a clean repository clone on Windows 11, Ubuntu 22.04 LTS, and the HAWK High-Performance Computing (HPC) environment. They created the Pixi environment, restored the archived datasets, and regenerated the original development outputs.

Notebook 09 runs separately. Its processed inputs are included in the dataset archive. The additional sensitivity analyses and revised figure layouts are outside the scope of version 1.0.0.

See the [README](README.md) for the article citation, licenses, and version information.
