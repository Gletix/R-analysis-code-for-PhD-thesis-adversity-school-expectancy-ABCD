# School Connectedness, Early Life Adversity, and Alcohol Expectancies: Analysis Code

This repository contains the R analysis code for the PhD thesis:

> **The role of school connectedness in the relationship between childhood adversity and the development of alcohol expectancies in alcohol-naive adolescents**
> Dhatsayini Rattambige | Australian Catholic University, Institute of Child Protection Studies
> Submitted April,2026

---

## Overview

This code supports the analysis examining whether school connectedness and school environment moderate the relationship between early life adversity and alcohol expectancy formation in alcohol-naive adolescents, using data from the **Adolescent Brain Cognitive Development (ABCD) Study**.

The analyses include:

- Construction of ELA+ adversity scores at baseline
- Scoring of global alcohol expectancy subscales at T4
- Construction of school connectedness and school environment subscale scores at T1 and T3
- Reliability analysis (Cronbach's alpha) and confirmatory factor analysis
- Moderation SEM models testing whether school factors buffer the adversity-to-expectancy pathway
- Timing analyses comparing school connectedness at T1 versus T3 as moderators

---

## Repository structure

This repository is self-contained. It includes all scripts needed to reproduce the full analysis from the raw ABCD data, including the data preparation steps shared with Study 3.

Scripts should be run **in order** (01 through 05).

| Script | Description |
|--------|-------------|
| `01_bs_setup.Rmd` | Constructs ELA+ adversity scores at baseline from ABCD items |
| `02_covariates.Rmd` | Extracts and processes control variables (age, sex, race/ethnicity, site, prenatal exposure, SES, T2 expectancies) |
| `03_expectancies.Rmd` | Scores global alcohol expectancy subscales at T4 in alcohol-naive participants |
| `04_school_connectedness.Rmd` | Constructs school connectedness and school environment scores at T1 and T3; includes reliability analysis and factor analysis validation |
| `05_school_analysis.Rmd` | Runs moderation SEM models addressing RQ1 (school connectedness), RQ2 (school environment), and RQ3 (timing effects) |

---

## Data access

The ABCD Study data are not included in this repository due to participant confidentiality agreements.

Researchers wishing to replicate or extend these analyses can apply for data access through the NIMH Data Archive:
- Website: [https://nda.nih.gov/abcd](https://nda.nih.gov/abcd)

**Note:** Before running any script, update the `core_path` and `abcd_path` variables at the top of each file to point to your local ABCD data folder.

---

## Software and packages

All analyses were conducted in **R** using R Markdown (.Rmd) files. The following packages are required:

| Package | Purpose |
|---------|---------|
| `tidyverse` | Data wrangling and visualisation |
| `readr` | Reading CSV files |
| `dplyr` | Data manipulation |
| `lavaan` | Structural equation modelling and confirmatory factor analysis |
| `psych` | Reliability analysis (Cronbach's alpha) |
| `Hmisc` | Correlation statistics |
| `knitr`, `kableExtra` | Table formatting and HTML export |
| `ggplot2` | Visualisation |
| `interactions` | Interaction plots for moderation models |
| `broom` | Tidying model output |

All packages can be installed from CRAN using `install.packages()`.

---

## Variable reference

| Variable | Description |
|----------|-------------|
| `src_subject_id` | Participant ID (ABCD Study identifier) |
| `ela_plus` | ELA+ composite adversity score (count of adversity types, 0-13) |
| `adversity_category` | Categorical adversity (0 = none, 1 = single type, 2 = multiple types) |
| `global_positive_expectancy` | Global positive alcohol expectancies at T4 (mean of 4 items, scale 1-5) |
| `global_negative_expectancy` | Global negative alcohol expectancies at T4 (mean of 3 items, scale 1-5) |
| `school_connectedness_t1` | School connectedness score at T1, standardised (6 items) |
| `school_connectedness_t3` | School connectedness score at T3, standardised (6 items) |
| `school_environment_t1` | School environment score at T1, standardised (6 items) |
| `school_environment_t3` | School environment score at T3, standardised (6 items) |
| `age_t4_years` | Age at T4 in years |
| `sex` | Sex (Male / Female / Other) |
| `race_ethnicity` | Race/ethnicity (White / Black / Hispanic / Asian / Other/Mixed) |
| `site_id` | Data collection site (random effect) |
| `family_id` | Family ID for siblings (random effect) |
| `prenatal_substance` | Any prenatal substance exposure (binary) |
| `income_numeric` | Household income (ordinal, 1-10) |

**School connectedness items (6 items, scale 1-4):**

| Item | Wording | Direction |
|------|---------|-----------|
| `school_8_y` | I like school because I do well in class | Positive |
| `school_9_y` | I feel I am just as smart as other kids my age | Positive |
| `school_10_y` | There are lots of chances to be part of class discussions or activities | Positive |
| `school_12_y` | In general, I like school a lot | Positive |
| `school_15_y` | Usually, school bores me | Negative (reversed) |
| `school_17_y` | Getting good grades is not so important to me | Negative (reversed) |

**School environment items (6 items, scale 1-4):**

| Item | Wording |
|------|---------|
| `school_2_y` | In my school, students have lots of chances to help decide things |
| `school_3_y` | I get along with my teachers |
| `school_4_y` | My teacher(s) notices when I am doing a good job |
| `school_5_y` | There are lots of chances for students to get involved in activities |
| `school_6_y` | I feel safe at my school |
| `school_7_y` | The school lets my parents know when I have done something well |

---

## Timepoints

| Label | ABCD eventname | Approximate age |
|-------|---------------|-----------------|
| T1 (Baseline) | `baseline_year_1_arm_1` | ~9-10 years |
| T3 | `2_year_follow_up_y_arm_1` | ~11-12 years |
| T4 | `3_year_follow_up_y_arm_1` | ~12-13 years |

---

## Contact

For questions about this code, please contact:

**Dhatsayini Rattambige**
Institute of Child Protection Studies, Australian Catholic University
dhatsayini.rattambige@acu.edu.au

---

## Citation

If you use or adapt this code, please cite the associated thesis:

> Rattambige, D. (2026). *The role of school connectedness in the relationship between childhood adversity and the development of alcohol expectancies in alcohol-naive adolescents*. Doctoral thesis, Australian Catholic University.
