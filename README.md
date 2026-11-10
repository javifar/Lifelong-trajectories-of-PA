# Leisure-Time Physical Activity and Lifelong Blood Pressure Trajectories

This repository contains the R Markdown analysis scripts accompanying the CORDELIA study of leisure-time physical activity (LTPA), blood pressure trajectories, and the age at which systolic and diastolic blood pressure thresholds are reached. The files attached contain information about the database preprocess, and the LTPA as exposure. We have not attached each exposure script, which is almost identical to LTPA

## Study overview

- **Population:** 15,504 adults in the current Results section and Table 1 (mean baseline age 53.2 years; 52.4% women).
- **Cohorts:** REGICOR-ACRISC, ILERVAS, and ARTPER.
- **Observation period:** routinely collected electronic health records from 1990 to 2024.
- **Age range:** population-level trajectories reconstructed between 30 and 90 years.
- **Exposure:** self-reported LTPA, classified into cohort-specific quartiles.
- **Outcomes:** systolic blood pressure (SBP/PAS) and diastolic blood pressure (DBP/PAD).

The supplied implementation estimates SBP and DBP trajectories separately and defines outcome-specific threshold events as the first recorded SBP value at or above 140 mmHg or the first recorded DBP value at or above 90 mmHg. Individuals with the corresponding threshold already present at baseline are excluded from that incidence analysis.

## Main findings described in the manuscript

- Higher LTPA was associated with more favorable age-related blood pressure profiles.
- The highest LTPA group generally showed slower increases in SBP and DBP during midlife.
- Higher LTPA was associated with a lower risk of reaching the systolic blood pressure threshold, with clearer associations among women.
- Analyses based on a cardiorespiratory-fitness polygenic risk score did not provide convergent evidence of a causal protective association.

## Repository contents

- `LTPA_both_sexes.Rmd`: pooled analysis of women and men, including spline mixed-effects models, sensitivity analyses excluding antihypertensive treatment adjustment, threshold-event survival analyses, separate figures, and multipanel figures.
- `LTPA_sex_stratified.Rmd`: the corresponding analyses run separately for men and women, including sex-specific exports and multipanel figures.

The analytical scripts were copied from the working files used for the current manuscript. The separate optimizer diagnostic file in the working directory is not included because it still represents an earlier specification that adjusted for BMI, whereas the current LTPA models do not adjust for BMI.

## Analytical framework

The trajectory models use cubic spline mixed-effects models with participant-level random effects and interactions between age and LTPA group. The pooled models adjust for sex, smoking, diabetes, hypercholesterolemia, antihypertensive treatment, cohort, birth year, and socioeconomic status. Sex-stratified models use the same covariates except sex.

Survival analyses use age as the time scale. Inverse probability weights are estimated from measured covariates, and weighted Kaplan-Meier curves and Cox proportional-hazards models are produced for the outcome-specific thresholds.

## Data availability

Individual-level data are **not included** in this public repository. The data contain health information and are subject to participant consent, ethics approvals, and applicable data-protection requirements. Access requests should follow the process described in the manuscript and be directed to the study principal investigator at `jmarrugat@researchmar.net`.

The expected prepared input is an RDS file named `PA_database_mvpa.rds`. The scripts assume, among others, participant and visit identifiers, visit date/age, PAS, PAD, LTPA group, sex, smoking, diabetes, hypercholesterolemia, antihypertensive treatment, cohort, birth year, and socioeconomic-status variables.

## How to run the analyses

1. Install the R packages listed in the setup section of each R Markdown file.
2. Open the selected `.Rmd` file in RStudio or another R Markdown-compatible environment.
3. At the beginning of the script, set the active `readRDS()` path to the prepared database and set `pa_root_results` to the desired output directory. Two example computer-specific paths are retained in each file, with one commented out.
4. Update or comment out the two local `source()` statements for `subset2.r` and `merge2.r` if those personal helper routines are not available in the same location.
5. Run the document from top to bottom. The pooled script should be run before interpreting pooled exports; the stratified script independently generates the male and female results.

The scripts create spreadsheet outputs for model estimates and survival results, individual PNG figures for splines, forest plots, and Kaplan-Meier curves, and additional multipanel figures assembled from the three plots.

## Contact

For questions about the analytical code: `jhernando1@researchmar.net`.

