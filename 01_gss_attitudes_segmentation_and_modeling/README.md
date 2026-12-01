# 01. GSS Spending Attitudes: Modeling and Segmentation (flagship)

**Status:** Analysis complete.

## Question
Which problems do Americans think the government should spend more or less on, which groups want more health spending, and do respondents fall into distinct "spending segments"?

## Data
General Social Survey (GSS), 2018, 2021, and 2022 waves (9,924 respondents), 15 spending questions (too little / about right / too much). Source: NORC, gss.norc.org. The analysis reads a cumulative extract, `GSS_all.csv`, which includes the survey design variables `newpsu`, `newstrat`, and `newweight`. The file is not included (see `Data/README.md`).

## Methods
- **Complex survey design** (strata, primary sampling units, weights) with `survey` and `srvyr`; weighted estimates with 95% confidence intervals.
- **Subgroup tests:** Rao-Scott design-based chi-square test and pairwise design-based tests with a Bonferroni adjustment.
- **Survey-weighted logistic regression** (`svyglm`, quasibinomial) with odds ratios, **standardized predicted probabilities** whose confidence intervals come from bootstrap replicate weights, a decile calibration check, and a comparison with the unweighted model.
- **Latent class analysis** (`poLCA`) of 15 ordinal items: models with 2 to 6 classes compared, stability checked across random starts, and segments sized and profiled with survey weights.
- **Wave comparison** with a joint Wald test for year and a test of change in segment mix.
- Written results use numbers computed from the data, and key claims are guarded by checks that stop the report if they stop being true.

## Main findings
1. Education, health, and the environment are the problems where most Americans want more spending. Foreign aid is the exception.
2. Party identification is the strongest predictor of wanting more health spending: about 81% of Democrats versus 52% of Republicans after adjusting for age, sex, race, education, and year.
3. Four segments emerge. Two follow party lines (about 41% of adults); the other 59% are split evenly between the parties.
4. Differences between waves are small and mostly confined to 2021, which used a different survey mode.

## Limitations
Cross-sectional, so associations only. Latent classes are a modeling choice and the model itself is unweighted. Respondents missing any spending answer are dropped from the segmentation. Survey mode changed around 2021.

## Run it
1. Install the packages: `install.packages(c("dplyr", "tidyr", "ggplot2", "survey", "srvyr", "poLCA"))`
2. Put `GSS_all.csv` in `Data/` (not included; see `Data/README.md`).
3. Open `Code/01_gss_spending_attitudes.Rmd` in RStudio and knit. It takes about three minutes. The HTML report is in `Reports/`.

Tested with R 4.3.3, survey 4.2, srvyr 1.3, poLCA 1.6, dplyr 1.1.4, ggplot2 3.4.4.
