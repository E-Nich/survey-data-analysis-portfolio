# 02. GSS Opinion Trends, 1972 to 2022

**Status:** Corrected. Rebuilt from earlier coursework (HW4 and HW5) after finding and correcting errors in the original analysis. The original versions are not included here.

## What it does
Tracks opinion across 34 General Social Survey waves on military and health spending, confidence in the military and medicine, and political orientation, then compares men and women and generations. All estimates use the survey design (strata, primary sampling units, weights) and carry 95% confidence intervals. It also tests whether differences between groups, and between 1973 and 2022, are larger than sampling noise.

## Methods
Complex survey design with `survey` and `srvyr`; weighted proportions with confidence intervals; design-based t-tests for subgroup and over-time differences; reproducible R Markdown with in-text numbers computed from the data.

## What was corrected from the original
1. **Reversed answer labels.** The GSS codes spending questions 1 = too little, 3 = too much. The original labeled them the other way, so its health and military conclusions were backwards.
2. **Wrong denominator** in the sex and generation charts (share of an answer group, not share of each group giving the answer).
3. **Added** confidence intervals and tests.
4. **Reproducibility:** relative file paths, no package installation inside the report.
5. **Written conclusions** were rewritten from the verified output.

## Limitations
Weights and design variables come from the course file and were not checked wave by wave against NORC documentation. Very long-run comparisons can reflect changes in GSS methods. Results are descriptive, not causal.

## Run it
1. Install the packages: `install.packages(c("dplyr", "tidyr", "ggplot2", "survey", "srvyr"))`
2. Put `GSS_all.csv` in `Data/` (not included; see `Data/README.md`).
3. Open `Code/02_gss_opinion_trends.Rmd` in RStudio and knit. The HTML report is in `Reports/`.

Tested with R 4.3.3, survey 4.2, dplyr 1.1.4, ggplot2 3.4.4.
