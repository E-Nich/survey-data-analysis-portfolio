# Data

The data file is **not included** in this repository.

These reports read `GSS_all.csv`, a cumulative extract of the General Social Survey (GSS, NORC at the University of Chicago, gss.norc.org) that was provided for a Penn State course. It includes the survey design variables `newpsu` (primary sampling unit), `newstrat` (stratum), and `newweight` (sampling weight).

Variables used: `year`, `age`, `sex`, `race`, `degree`, `partyid`, `polviews`, `cohort`, `natspac`, `natenvir`, `natheal`, `natcity`, `natcrime`, `natdrug`, `nateduc`, `natrace`, `natarms`, `nataid`, `natfare`, `natroad`, `natsoc`, `natmass`, `natpark`, `conarmy`, `conmedic`.

The public GSS data are available free from NORC. To reproduce this analysis from the NORC release, the design and weight variables would need to be mapped to the NORC names, and the code would need small changes. That adaptation is planned.
