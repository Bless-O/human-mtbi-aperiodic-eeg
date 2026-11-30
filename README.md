# Parameterized Resting-State EEG in Mild & Chronic TBI

An automated BIDS-to-`specparam` pipeline analyzing resting-state EEG from OpenNeuro [`ds003522`](https://openneuro.org/datasets/ds003522) (*N* = 96: Controls, Sub-acute mTBI, and Chronic TBI). It separates broadband aperiodic (1/*f*) activity from periodic alpha oscillations at baseline and across follow-up sessions. The cross-sectional alpha result replicates Nwakamma et al. (2024) on the same dataset; the age-adjusted aperiodic analysis, the Chronic TBI comparison, and the longitudinal attrition audit extend it.

## Key Findings

### 1. Aperiodic parameters tracked age; posterior IAF differed by group (`ses-01`, *N* = 96: 27 Control, 44 Sub-acute mTBI, 25 Chronic TBI)
The starting hypothesis was that, if mild TBI shifts cortical excitation/inhibition (E/I) balance, it should flatten the aperiodic (1/*f*) exponent, an indirect proxy for E/I balance.

* **Aperiodic (exponent & offset):** Neither Sub-acute mTBI nor Chronic TBI differed from Controls in Eyes-Closed or Eyes-Open rest after adjusting for age and sex (LMM exponent, Sub-acute mTBI: EC *β* = −0.008, 95% CI [−0.130, 0.115]; EO *β* = −0.033, 95% CI [−0.139, 0.072]. Chronic TBI: EC *β* = −0.035, 95% CI [−0.175, 0.105]; EO *β* = −0.038, 95% CI [−0.158, 0.082]; all exponent and offset group terms *p* ≥ 0.53). The data did not support the hypothesis, although a null result at this sample size cannot exclude a small effect. The raw drop in Chronic TBI coincided with that group being older (mean 36.0 vs. 30.7 years in Controls); age was associated with a lower exponent (EC *β* = −0.008/yr, *p* = 0.001; EO *β* = −0.010/yr, *p* < 0.001) and lower offset (both *p* < 0.001).
* **Periodic (posterior alpha):** Eyes-Closed posterior Individual Alpha Frequency (IAF, 7–13 Hz; *n* = 90: 27 Control, 43 Sub-acute mTBI, 20 Chronic TBI) was lower in TBI than in Controls when the two TBI groups were pooled: −0.45 Hz (95% CI −0.89 to −0.02, *p* = 0.042; OLS adjusted for age and sex). Neither group differed significantly from Controls on its own (Sub-acute mTBI −0.47 Hz, 95% CI −0.94 to 0.004, *p* = 0.052; Chronic TBI −0.42 Hz, 95% CI −0.99 to 0.14, *p* = 0.142). In a separate specification (the `ses-01` group term of the longitudinal LMM, Sub-acute mTBI vs. Controls only; see Methods) the difference was −0.56 Hz (95% CI −1.00 to −0.13, *p* = 0.012). Age (*p* = 0.56) and sex (*p* = 0.31) were not associated with IAF, and alpha peak power did not differ (*β* = −0.016, 95% CI −0.22 to 0.19, *p* = 0.88). This is consistent with the aperiodic-adjusted alpha slowing reported by Nwakamma et al. (2024), who used a frontoparietal network rather than a posterior ROI.
* **Caveats:** The two components behave differently here, but this is not a formal dissociation: no group × component interaction was tested, and non-significant terms are not evidence of zero effect. The alpha analysis was run after the aperiodic exponent and offset showed no group effect, and *p*-values are uncorrected across these analyses; the alpha result draws its weight mainly from replicating prior work.

![Aperiodic exponent vs. age and posterior IAF by group](figures/fig1_aperiodic_age_alpha_group.png)
*Panels show unadjusted values; group comparisons in the text are adjusted for age and sex.*

### 2. Longitudinal Attrition Audit (`ses-01` → `ses-02` → `ses-03`)
Follow-up sessions took place ~2 months (range 1.5–3) and ~4 months (range 3–5) after `ses-01`, and the dataset authors note substantial attrition across sessions. A standard LMM across all available sessions (*n* = 175 recordings) yields a significant `Group × Session` interaction (*β* = +0.43 Hz, *p* = 0.025 at ~2 months; *β* = +0.62 Hz, *p* = 0.003 at ~4 months), which on its face suggests alpha recovery. Paired completer analyses show that this interaction cannot be read as within-subject recovery in mTBI:

* **Within-subject mTBI change:** Paired Sub-acute mTBI completers (*n* = 28; a further 5 returners had no QC-passing `ses-02` alpha peak) showed a non-significant upward shift (+0.191 Hz, *t* = +1.40, *p* = 0.172).
* **Control drift:** Paired Controls (*n* = 24) showed a downward shift of −0.178 Hz between `ses-01` and `ses-02` (*t* = −3.26, *p* = 0.0034), and the LMM estimated a Control decrease of −0.34 Hz by `ses-03` (*p* = 0.026). Much of the interaction therefore reflects Controls moving down rather than mTBI moving up. The cause of the drift was not tested; reduced novelty or arousal at repeat visits is one possibility.
* **Baseline difference between returners and dropouts:** Sub-acute mTBI participants who did not attend `ses-02` (*n* = 10) had a lower mean baseline IAF than those who returned (*n* = 33): 9.64 vs. 10.16 Hz, a difference of 0.52 Hz (Welch *t* = 1.27, *p* = 0.226). This difference was not significant, so selective attrition remains a possibility rather than an established confound.

![Longitudinal trajectory and baseline IAF by retention](figures/fig2_longitudinal_and_attrition.png)
*Panel A: mean ± SE of all available recordings per session (not restricted to completers). Panel B: `ses-01` IAF in Sub-acute mTBI participants who did vs. did not attend `ses-02`.*

## Pipeline & Methods

1. **Data Ingestion:** Automated BIDS fetching via `openneuro-py` (`ds003522`), isolating embedded 2-minute Eyes-Open (`S  1`) and Eyes-Closed (`S  3`) resting blocks (typically 60 × 2 s epochs per condition; minimum 30) from EEGLAB (`.set`/`.fdt`) recordings.
2. **Preprocessing (`MNE-Python` + `mne-icalabel`):**
   * *Aperiodic analysis:* 250 Hz resampling, 1–100 Hz FIR bandpass + 60 Hz notch, robust MAD-based bad-channel interpolation, average referencing, and Extended Infomax ICA with automated ICLabel artifact rejection (*p* ≥ 0.70).
   * *Alpha analyses:* posterior ROI only (O1, Oz, O2, PO3, PO4, P3, Pz, P4), 250 Hz resampling, 1–45 Hz FIR bandpass, 2 s Eyes-Closed epochs; no ICA or bad-channel interpolation. The longitudinal IAF specification additionally re-referenced to the average of these eight posterior channels.
3. **Spectral Parameterization (`specparam`):** Welch PSD fitted over 2–40 Hz with an *R*² ≥ 0.90 quality-control threshold. Aperiodic and cross-sectional alpha analyses used `n_fft=500` (0.5 Hz resolution). The longitudinal IAF specification used `n_fft=2000` on 2 s segments; this zero-padding gives 0.125 Hz bin spacing but does not improve the underlying 0.5 Hz frequency resolution.
4. **Statistical Modeling (`statsmodels`, `scipy`):** Linear Mixed-Effects Models with subject random intercepts for aperiodic ROI parameters and longitudinal IAF; OLS for cross-sectional IAF and alpha peak power (one posterior ROI value per subject); age and sex covariates throughout. Paired *t*-tests for completer checks; Welch *t*-test for returners vs. non-attenders, with attendance defined by the presence of a `ses-02` recording regardless of QC.

## Data & Prior Work

* **Dataset:** Cavanagh, J. F., & Quinn, D. (2021). *EEG: Three-Stim Auditory Oddball and Rest in Acute and Chronic TBI* (Version 1.1.0) [Data set]. OpenNeuro. https://doi.org/10.18112/openneuro.ds003522.v1.1.0 (License: CC0)
* **Original study:** Cavanagh, J. F., Wilson, J. K., Rieger, R. E., Gill, D., Broadway, J. M., Story Remer, J. H., Fratzke, V., Mayer, A. R., & Quinn, D. K. (2019). ERPs predict symptomatic distress and recovery in sub-acute mild traumatic brain injury. *Neuropsychologia*, 132, 107125. https://doi.org/10.1016/j.neuropsychologia.2019.107125
* **Prior finding replicated:** Nwakamma, M. C., Stillman, A. M., Gabard-Durnam, L. J., Cavanagh, J. F., Hillman, C. H., & Morris, T. P. (2024). Slowing of parameterized resting-state electroencephalography after mild traumatic brain injury. *Neurotrauma Reports*, 5(1), 448–461. https://doi.org/10.1089/neur.2024.0004

## Repository Structure

```text
├── notebooks/
│   └── ds003522_rest_specparam_pipeline.ipynb   # End-to-end extraction, LMMs, and plotting
├── data/
│   ├── ds003522_rest_pilot.csv                  # ses-01 aperiodic ROI parameters (N=96)
│   ├── ds003522_ses01_alpha_allgroups.csv       # ses-01 posterior alpha CF/PW (n=90)
│   └── ds003522_longitudinal_alpha_hires.csv    # Longitudinal ses-01/02/03 high-res IAF
├── figures/
│   ├── fig1_aperiodic_age_alpha_group.png
│   └── fig2_longitudinal_and_attrition.png
└── README.md
```
