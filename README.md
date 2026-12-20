# PFAS-TK-LLM

## A Systematic Evidence Map and Quantitative Database of PFAS Toxicokinetics Using Large Language Models

Chen Q, Wu PY, Kamineni VN, Zhang Z, Merugu S, Thomas GM, Lin Z. (2026). A systematic evidence map and quantitative database of PFAS toxicokinetics using large language models. Under review.

## Overview

This repository contains the code used to develop and characterize a toxicokinetics (TK) database for per- and polyfluoroalkyl substances (PFAS).

The literature inventory included 662 publications covering 149 PFAS. A total of 345 publications contributed 20,286 concentration records and 3,584 TK parameter records for 58 PFAS to the primary analyses.

## Repository Contents

- [`PFAS_LLM_GitHub_clean.ipynb`](PFAS_LLM_GitHub_clean.ipynb) – Reference code for LLM-assisted screening and extraction of study characteristics in the initial search.

### Quantitative TK Analysis

- [`PFAS_TK_ETAP_R1.ipynb`](PFAS_TK_ETAP_R1.ipynb) – Python notebook for generating Tables 1 and 2, Supplementary Tables S1–S8, Figures 3 and 4, and Supplementary Figures S1–S3.
- `Analysis_input.xlsx` – Curated input workbook used for the quantitative analyses.

Figures 1 and 2 were prepared separately.

## Running the Quantitative Analysis

1. Open `PFAS_TK_ETAP_R1.ipynb` in [Google Colab](https://colab.research.google.com/) and select **Runtime > Run all**.
2. Upload `Analysis_input.xlsx` when prompted. Preserve the original worksheet names and column order. The supplementary tables omit the record identifiers and selection fields required by the notebook.
3. The final cell downloads `PFAS_TK_results.zip`, which contains the Excel tables, figures in PDF and PNG formats, and source data for the elimination half-lives shown in Figure S3.

The quantitative analysis starts with the curated workbook and does not require a large language model (LLM) or an API key.

## Software

- `gpt-oss-120b` (OpenAI) via the University of Florida’s NaviGator system – initial literature screening and extraction of study characteristics
- Python and Google Colab – quantitative analyses and preparation of tables and figures
