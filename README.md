# 30 Days of Python for Neuroscience

This is my learning log from a month of getting comfortable with Python for neuroscience and biomedical data. I worked through the basics first, then NumPy and pandas, then plotting and statistics, and finished with a small research project on a public EEG dataset.

Each week has my notes as notebooks, written while I was learning. At the end of each week there is a practice notebook with problems I set myself and my solutions. Whenever I could, I practised on real data from PhysioNet rather than toy examples.

## What I covered

| Week | Topics | Data I practised on |
|---|---|---|
| [Week 1 · Python basics](week1_python_basics) | variables and types, loops and conditions, functions, lists, dictionaries, sets, first NumPy arrays | simulated neurons and reaction times |
| [Week 2 · NumPy and pandas](week2_numpy_pandas) | arrays, broadcasting, epoching signals; DataFrames, loading CSV files, cleaning a messy dataset, exploring with `groupby` | participant table of an EEG study; PTB-XL metadata (21,799 ECGs) |
| [Week 3 · Visualisation and statistics](week3_visualisation_statistics) | Matplotlib; mean, SD, correlation; distributions and Q–Q plots; t-tests, chi-square, effect sizes, multiple comparisons, power | PTB-XL, simulated experiments |
| [Week 4 · My first research project](week4_research_project) | a full EEG analysis: reading EDF files, power spectra, band power, paired statistics, FDR-corrected scalp maps, a short report | EEG during mental arithmetic (36 participants) |

## Week 4 project: does mental arithmetic change alpha waves?

<p align="center">
  <img src="week4_research_project/figures/fig2_spectrum.png" width="49%">
  <img src="week4_research_project/figures/fig4_topography.png" width="49%">
</p>

Alpha power (8–13 Hz) dropped when participants did serial subtraction compared with rest. Relative alpha went from 0.32 to 0.25 (paired t(35) = −4.64, p < 0.001), and it was lower in 32 of the 36 people. The drop was strongest over the back of the head (O1, P3, Pz), and it was not related to how well people did the arithmetic. My write-up is in [week4_research_project/report.md](week4_research_project/report.md).

## Things I want to remember

- Decide whether the unit of analysis is a recording or a person *before* summarising data.
- Look at the plot before trusting a correlation coefficient.
- With large samples almost everything is "significant", so effect sizes matter more than p-values.
- When the same people are measured twice, use a paired test.
- Write down every cleaning decision; it made the analysis much easier to repeat.

## Running the notebooks

```bash
pip install -r requirements.txt
jupyter notebook
```

The datasets are downloaded from PhysioNet into `data/` the first time a notebook needs them. Week 2 needs about 7 MB and Week 4 about 175 MB. `week2_numpy_pandas/03_loading_and_cleaning.ipynb` creates the cleaned PTB-XL table that later notebooks use.

## Data

- Zyma I. et al. (2019). Electroencephalograms during mental arithmetic task performance. *Data*, 4(1), 14. [PhysioNet](https://physionet.org/content/eegmat/1.0.0/)
- Wagner P. et al. (2020). PTB-XL, a large publicly available electrocardiography dataset. *Scientific Data*, 7, 154. [PhysioNet](https://physionet.org/content/ptb-xl/1.0.3/), CC BY 4.0
- Goldberger A. et al. (2000). PhysioBank, PhysioToolkit, and PhysioNet. *Circulation*, 101(23), e215–e220.
