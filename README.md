# BQVAR Reproducibility Package

## Article title

**Geopolitical Shocks and Tail Dynamics in Gold Returns: A Quantile VAR Approach to Asymmetric Risk Transmission**

## Purpose

This repository provides a reproducible Python workflow for the empirical analysis reported in the article.

The workflow estimates a Quantile Vector Autoregression system, evaluates quantile-specific predictive performance, computes Quantile Impulse Response Functions, estimates a complementary VAR-QR block, produces forecast-density figures, and summarizes system-wide shock transmission.

## Repository files

```text
BQVAR_Gold_Geopolitical_Risk_Reproducibility.ipynb
README_reproducibility.md
requirements.txt
```

## Required input data

Place the empirical Excel file in the repository root directory with this exact name:

```text
BQVAR.xlsx
```

The file should contain the following columns:

```text
Date, gpr, gold_ret, brent_ret, natgas_ret, usd_index, real_rate, gscpi_index, gepu_index
```

The notebook internally reorders the variables as:

```text
gpr, gscpi_index, gepu_index, brent_ret, natgas_ret, real_rate, usd_index, gold_ret
```

## Sample period

```text
February 1997 to March 2026
```

## Python environment

Create and activate a clean environment:

```bash
conda create -n bqvar python=3.11 -y
conda activate bqvar
pip install -r requirements.txt
python -m ipykernel install --user --name bqvar --display-name "Python (BQVAR)"
```

## Running the notebook

Open JupyterLab:

```bash
jupyter lab
```

Then open:

```text
BQVAR_Gold_Geopolitical_Risk_Reproducibility.ipynb
```

Run all cells from top to bottom.

All tables and figures will be saved in:

```text
outputs/
```

## Main outputs

```text
summary_statistics.xlsx
Distribution_Statistics_Research_Variables.xlsx
qvar_coefficient_summary.txt
quantile_selection_ranking.xlsx
varqr_conditional_variance.xlsx
varqr_forecast_quantiles_13_months.xlsx
System_QVAR_Transmission_Summary_All_Quantiles.xlsx
System_QVAR_Transmission_Matrices_By_Quantile.xlsx
```

## Manuscript statement

> Replication codes are available in the author’s GitHub repository. The repository includes a Jupyter notebook, package requirements, and step-by-step instructions for reproducing the QVAR, VAR-QR, quantile-selection, QIRF, forecasting, and system-wide transmission results.

## Data availability wording

> The processed dataset is available from the author upon reasonable request. The replication notebook is publicly available and can be executed after placing the dataset in the required format.

## License suggestion

Recommended license:

```text
MIT License
```
