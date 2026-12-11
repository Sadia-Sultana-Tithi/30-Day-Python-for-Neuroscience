# 30 Days of Python for Neuroscience

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white) ![MNE](https://img.shields.io/badge/MNE--Python-EEG-orange)

A four-week path from Python basics to a first real neuroscience research project. Each week builds on the previous one, from beginner to more advanced material. Every notebook is executed, so outputs and figures are visible on GitHub, and every week ends with exercises and worked solutions.

All examples use biological data: neurons and spike trains, reaction times, ECG patient records and EEG recordings.

## Roadmap

| Week | Topics | Data | Folder |
|---|---|---|---|
| **1 · Python basics** | variables and types, conditions and loops, functions, lists, dictionaries, sets, first NumPy arrays; 10 exercises | simulated neurons and reaction times | [`week1_python_basics`](week1_python_basics) |
| **2 · NumPy and pandas** | arrays, slicing, broadcasting, epoching; DataFrames; loading CSV files, cleaning a messy real dataset, exploring with `groupby`; 9 exercises | EEG-study participant table; PTB-XL metadata for 21,799 ECGs | [`week2_numpy_pandas`](week2_numpy_pandas) |
| **3 · Visualisation and statistics** | Matplotlib; mean, median, SD, IQR, correlation; normal and skewed distributions, Q–Q plots, central limit theorem; t-tests, chi-square, effect sizes, multiple comparisons, power; 7 exercises | PTB-XL, simulated experiments | [`week3_visualisation_statistics`](week3_visualisation_statistics) |
| **4 · First research project** | a complete EEG analysis: loading EDF files, power spectra, band power, paired statistics, FDR-corrected scalp maps; a short report | EEG during mental arithmetic (36 participants) | [`week4_research_project`](week4_research_project) |

## Week 4 result: mental arithmetic suppresses the alpha rhythm

<p align="center">
  <img src="week4_research_project/figures/fig2_spectrum.png" width="49%">
  <img src="week4_research_project/figures/fig4_topography.png" width="49%">
</p>

Across 36 participants, relative alpha power (8–13 Hz) fell from 0.32 at rest to 0.25 during serial subtraction (paired t(35) = −4.64, p < 0.001, d_z = −0.77; lower in 32 of 36 people). The decrease was strongest over occipital and parietal electrodes (O1, P3, Pz). Theta and beta did not change reliably, and the size of the alpha change was not related to arithmetic performance. Full write-up: **[week4_research_project/report.md](week4_research_project/report.md)**.

## How to use

```bash
git clone https://github.com/Sadia-Sultana-Tithi/30-Day-Python-for-Neuroscience.git
cd 30-Day-Python-for-Neuroscience
pip install -r requirements.txt
jupyter notebook
```

- Work through the folders in order, and open each week's lessons (`01_…` to `04_…`) before its `exercises.ipynb`.
- The data are downloaded automatically from PhysioNet into `data/` the first time they are needed:
  - Week 2 needs about 7 MB;
  - Week 4 needs about 175 MB.
- Run `week2_numpy_pandas/03_loading_and_cleaning.ipynb` before the Week 2–3 notebooks that use PTB-XL. It creates `data/processed/ptbxl_clean.csv`.

## Repository structure

```
week1_python_basics/              01–04 lessons, exercises, solutions
week2_numpy_pandas/               01–04 lessons, exercises, solutions
week3_visualisation_statistics/   01–04 lessons, exercises, solutions
week4_research_project/           eeg_mental_arithmetic.ipynb, report.md, figures/
data/                             downloaded on first run (not tracked)
```

## Datasets

- **EEG During Mental Arithmetic Tasks.** Zyma I. et al. (2019). Electroencephalograms during mental arithmetic task performance. *Data*, 4(1), 14. Available on [PhysioNet](https://physionet.org/content/eegmat/1.0.0/); see that page for the licence.
- **PTB-XL.** Wagner P. et al. (2020). PTB-XL, a large publicly available electrocardiography dataset. *Scientific Data*, 7, 154. Available on [PhysioNet](https://physionet.org/content/ptb-xl/1.0.3/), CC BY 4.0.
- Both datasets: Goldberger A. et al. (2000). PhysioBank, PhysioToolkit, and PhysioNet. *Circulation*, 101(23), e215–e220.
