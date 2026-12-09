# Leisure-Time Physical Activity and Lifelong Blood Pressure Trajectories

This repository contains the R Markdown analysis scripts accompanying the CORDELIA study of leisure-time physical activity (LTPA), blood pressure trajectories, and the age at which systolic and diastolic blood pressure thresholds are reached. The files attached contain information about the database preprocess, and the LTPA as exposure. We have not attached each exposure script, which is almost identical to LTPA

## Study overview

- **Population:** 15,504 adults in the current Results section.
- **Cohorts:** REGICOR-ACRISC, ILERVAS, and ARTPER.
- **Observation period:** routinely collected electronic health records from 1990 to 2024.
- **Age range:** population-level trajectories reconstructed between 30 and 90 years.
- **Exposure:** self-reported LTPA stratified into 2 levels (below and above the median). Not shown but replicated in MVLTPA and CRF-PRSs.
- **Outcomes:** systolic blood pressure (SBP/PAS) and diastolic blood pressure (DBP/PAD).

The supplied implementation estimates SBP and DBP trajectories separately and defines outcome-specific threshold events as the first recorded SBP value at or above 140 mmHg or the first recorded DBP value at or above 90 mmHg. Individuals with the corresponding threshold already present at baseline are excluded from that incidence analysis.

## Main findings described in the manuscript

- Higher LTPA was associated with more favorable age-related blood pressure profiles.
- The highest LTPA group generally showed slower increases in SBP and DBP during midlife.
- Higher LTPA was associated with a lower risk of reaching the systolic blood pressure threshold, with clearer associations among women.
- Analyses based on a cardiorespiratory-fitness polygenic risk score did not provide convergent evidence of a causal protective association.

## Repository contents

- `LTPA_both_sexes.Rmd`: pooled analysis of women and men, including spline mixed-effects models, sensitivity analyses excluding antihypertensive treatment adjustment, threshold-event survival analyses, separate figures, and multipanel figures.
- `MR.Rmd`: mendelian randomization assumptions 



## Analytical framework

The trajectory models use cubic spline mixed-effects models with participant-level random effects and interactions between age and LTPA group. The pooled models adjust for sex, smoking, diabetes, hypercholesterolemia, body mass index (BMI), antihypertensive treatment, cohort, birth year, and socioeconomic status. Sex-stratified models use the same covariates except sex.

Survival analyses use age as the time scale. Inverse probability weights are estimated from measured covariates, and weighted Kaplan-Meier curves and Cox proportional-hazards models are produced for the outcome-specific thresholds.

## Polygenic Risk Scores (PRS)

Polygenic risk scores (PRS) were computed using PRS-CS with weights derived from publicly available genome-wide association studies (GWAS). The following GWAS summary statistics were used:

Cardiorespiratory fitness (CRF), both sexes – ID: ebi-a-GCST90093316.
n = 70,783; Hanscombe et al.

Cardiorespiratory fitness (CRF), women only – ID: ebi-a-GCST90093318.
n = 36,364; Hanscombe et al.

Cardiorespiratory fitness (CRF), men only – ID: ebi-a-GCST90093317.
n = 34,419; Hanscombe et al.

PRS were generated using the PRS-CS framework and incorporated into the analytical pipeline together with the LTPA and MVLTPA analyses. All analyses were conducted both in the overall sample and stratified by sex. For reproducibility purposes, this repository includes only the scripts corresponding to the general LTPA analyses, as the remaining analyses follow the same structure.


## Data availability

Individual-level data are **not included** in this public repository. The data contain health information and are subject to participant consent, ethics approvals, and applicable data-protection requirements. Access requests should follow the process described in the manuscript and be directed to the study principal investigator at `jmarrugat@researchmar.net`.

The expected prepared input is an RDS file named `PA_database_mvpa.rds`. The scripts assume, among others, participant and visit identifiers, visit date/age, PAS, PAD, LTPA group, sex, smoking, diabetes, BMI, hypercholesterolemia, antihypertensive treatment, cohort, birth year, and socioeconomic-status variables.


## Contact

For questions about the analytical code: `jhernando1@researchmar.net`.

