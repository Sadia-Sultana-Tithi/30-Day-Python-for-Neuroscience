# Mental arithmetic suppresses posterior alpha oscillations: a re-analysis of a public EEG dataset

*Week 4 research project · Analysis: [eeg_mental_arithmetic.ipynb](eeg_mental_arithmetic.ipynb)*

## Background

Alpha oscillations (8–13 Hz) dominate the EEG of a relaxed, awake person, especially over the back of the head. When the cortex becomes engaged in a task, alpha power usually drops ("event-related desynchronisation"). This is often read as release from inhibition in task-relevant areas. Mental arithmetic needs working memory and sustained attention, so we expected it to reduce alpha.

**Questions:**
1. Is alpha power lower during mental arithmetic than at rest?
2. Where on the scalp is the change largest?
3. Is the change related to how well participants performed?

## Methods

**Data.** The public *EEG During Mental Arithmetic Tasks* dataset (Zyma et al., 2019; PhysioNet). It includes 36 healthy volunteers aged 16–26, recorded with 19 EEG channels (10–20 system) at 500 Hz. Each participant has an artefact-free 3-minute rest recording and a 1-minute recording during serial subtraction of a two-digit number from a four-digit number. Participants completed 1–35 subtractions in 4 minutes (mean 17.6), and 26 were rated "good counters".

**Analysis.**
- **Spectra.** Power spectral density was estimated for each channel with Welch's method (2-s Hann windows, 50% overlap, 0.5 Hz resolution).
- **Band power.** Theta (4–8 Hz), alpha (8–13 Hz) and beta (13–30 Hz) power was expressed relative to total 1–30 Hz power, which reduces differences in overall amplitude between people.
- **Main comparison.** Rest and task were compared within participants with paired t-tests, checked with Wilcoxon signed-rank tests. Effect sizes are given as d_z.
- **Scalp map.** Each of the 19 channels was tested separately, with false discovery rate (Benjamini–Hochberg) correction.
- **Robustness checks:**
  - using only the last 60 s of rest, so the conditions have equal length;
  - using absolute (log) alpha power;
  - excluding the 10 poor counters.
- **Performance.** The alpha change was correlated with the number of subtractions (Spearman).

## Results

**Alpha decreased during mental arithmetic** (Figures 1–3).
- Relative alpha power averaged over all channels fell from 0.324 at rest to 0.248 during the task.
- The change was −0.076, with 95% CI [−0.109, −0.042], t(35) = −4.64, p = 4.8 × 10⁻⁵, d_z = −0.77, and Wilcoxon p < 10⁻⁵.
- Alpha decreased in 32 of 36 participants.

The spectra (Figure 2) show a lower ~10 Hz peak during the task, while power at other frequencies is much more similar.

| Band | Rest | Task | Change [95% CI] | p (paired t) |
|---|---|---|---|---|
| Theta 4–8 Hz | 0.158 | 0.167 | +0.010 [−0.001, +0.021] | 0.09 |
| **Alpha 8–13 Hz** | **0.324** | **0.248** | **−0.076 [−0.109, −0.042]** | **4.8 × 10⁻⁵** |
| Beta 13–30 Hz | 0.126 | 0.129 | +0.003 [−0.007, +0.014] | 0.49 |

**The effect is robust.** It held:
- with equal-length data (t = −4.24, p = 1.6 × 10⁻⁴);
- for absolute log alpha power (t = −5.92, p < 10⁻⁶);
- among good counters only (n = 26, t = −4.32, p = 2.2 × 10⁻⁴).

**Topography** (Figure 4). The decrease was present at every electrode, and all 19 survived FDR correction. It was largest over the left occipital and parietal sites (O1 −0.112, P3 −0.107, Pz −0.099, P4 −0.094) and smallest over the temporal sites (T3, T4).

**Performance.** The alpha change was not related to the number of subtractions (Spearman ρ = −0.10, p = 0.57), and it was similar in good and poor counters (−0.073 vs −0.083).

| | |
|---|---|
| ![Figure 1](figures/fig1_raw_eeg.png) | ![Figure 2](figures/fig2_spectrum.png) |
| ![Figure 3](figures/fig3_paired_alpha.png) | ![Figure 4](figures/fig4_topography.png) |

## Discussion

Mental arithmetic produced a large and consistent drop in alpha power, strongest over parieto-occipital cortex. This fits the classic picture of alpha desynchronisation when the brain moves from rest to active processing. Parietal cortex is also involved in numerical processing. The posterior maximum, however, matches where resting alpha is largest, so part of the topography may reflect where alpha is strongest rather than where arithmetic happens. We found no frontal theta increase, which has been reported in some working-memory studies. It may need a finer spatial or time-resolved analysis.

The lack of a link with performance means the alpha drop marks *being engaged in the task* rather than *how well* it was done. With 36 people, though, only fairly strong correlations could be detected.

**Limitations:**
- **Task differed from rest in more than arithmetic.** The task also involved effort and arousal, which can reduce alpha on their own, so the contrast is not specific to calculation.
- **Fixed order.** Rest always came before the task, so time-on-experiment is confounded with condition.
- **Short recordings and few channels.** The task lasted only 60 s, and 19 channels allow only coarse topography.
- **Relative power.** It depends on the other bands, although absolute power gave the same result.

## Conclusion

In this public dataset, mental arithmetic reliably reduced EEG alpha power, especially over posterior cortex, in almost every participant. The size of the reduction did not predict arithmetic performance.

## References

- Zyma I. et al. (2019). Electroencephalograms during mental arithmetic task performance. *Data*, 4(1), 14. https://doi.org/10.3390/data4010014
- Goldberger A. et al. (2000). PhysioBank, PhysioToolkit, and PhysioNet. *Circulation*, 101(23), e215–e220.
- Pfurtscheller G., Lopes da Silva F. H. (1999). Event-related EEG/MEG synchronization and desynchronization: basic principles. *Clinical Neurophysiology*, 110(11), 1842–1857.
- Klimesch W. (1999). EEG alpha and theta oscillations reflect cognitive and memory performance: a review and analysis. *Brain Research Reviews*, 29(2–3), 169–195.
