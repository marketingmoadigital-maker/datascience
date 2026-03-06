# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a data science project (Google Colab / Jupyter Notebook) analyzing the relationship between Big Five personality traits and substance consumption patterns using the [UCI Drug Consumption (Quantified) dataset](https://archive.ics.uci.edu/ml/datasets/Drug+consumption+%28quantified%29) — 1,885 individuals, 18 substances, demographic + personality features.

## Working with the Notebook

The single notebook `ProyectoFinal.ipynb` is the entire project. It is designed to run in Google Colab or a local Jupyter environment with standard data science libraries (pandas, numpy, matplotlib, seaborn, scikit-learn).

To run locally:
```bash
jupyter notebook ProyectoFinal.ipynb
# or
jupyter lab ProyectoFinal.ipynb
```

## Notebook Structure

The notebook follows this pipeline in order:

1. **Abstract & Hypotheses** — Four hypotheses (H1–H4) around impulsivity, neuroticism, education level, and cannabis classification.
2. **EDA** — Univariate, bivariate, and multivariate visualizations of personality scores and substance use frequencies.
3. **Preprocessing** — Feature encoding, scaling, and automated feature selection.
4. **Modeling** — Logistic Regression and Decision Tree classifiers with stratified 5-fold cross-validation.
5. **Results & Conclusions** — Validation of each hypothesis.

## Key Dataset Details

- **Features:** NEO-FFI-R Big Five scores (Openness, Conscientiousness, Extraversion, Agreeableness, Neuroticism), plus Impulsiveness (BIS-11) and Sensation Seeking (ImpSS).
- **Target variables:** Consumption frequency of 18 substances (Never, Over a decade ago, Last decade, Last year, Last month, Last week, Last day).
- **Primary classification target (H4):** Cannabis user vs. non-user, target accuracy > 70%.
