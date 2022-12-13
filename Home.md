# Welcome to the YEAB wiki!

Yeab Ease the Analysis of Behavior (YEAB) is an R package that implements

1. Several metrics from information theory as the Kullback-Leibler divergence and Mutual information, for discrete as well as continuous variables.
1. Custom routines of Experimental Analysis of Behavior. For example, functions to process data from MED operant boxes.
1. Several common analysis, like fitting hyperbolic and exponential models to delay discounting tasks, fitting the biexponential model to IRTs from variable interval schedules, etc.

## Getting started

Install the package using devtools

```r
devtools::install_github('jealcalat/YEAB')
```

A prompt can ask you something like

```
These packages have more recent versions available.
It is recommended to update all of them.
Which would you like to update?

1: All                                 
2: CRAN packages only                  
3: None  
```

Choose 3 is recommended (don't update any package). 

To use `YEAB` just load it with

```r
library(YEAB)
```

## Examples

### Individual trial analysis in the peak procedure

This algorithm maximize the sum of three areas shown in the next figure by an exhaustive search of any possible combination of two pairs of response times (the time in the interval at which the animal responds, not the latency of the first response). It's an implementation of Church et al, 1994.

<div align="center">
 <img src="https://github.com/jealcalat/start_stop_peak_procedure/blob/main/lhl_diagramm-1.png" width="350">
</div>

Load data from a peak trial of $3\times T$ with $T=60$ s.

```r
 data("r_times")
```

Now apply the algorithm

```r
bps <- low1_s1_high_s2_low2(r_times = r_times, trial_duration = 180)
bps
# results:
#  start stop spread       r2  mid        r1        r3
#1  44.2 89.4   45.2 2.212389 66.8 0.0678733 0.3311258
```

The estimated _start_ and _stop_ times in this specific example are shown in dashed red lines in the following figure. The mid point (the peak time in the timing lingo) is shown in black.

<div align="center">
 <img src="https://github.com/jealcalat/start_stop_peak_procedure/blob/main/peak_trial_with_start_stop.svg" width="450">
</div>

The figure can be reproduced with the following code

```r
par(mar = c(4, 4.5, 1, 1))
plot(
     density(
     r_times,
     adjust = 0.8,
     from = 0,
     to = 180
     ),
           main = "",
           ylab = expression(italic(p(t[R]))),
           xlab = "time in peak trial"
         )
         abline(v = 60, lty = 2)
         abline(v = c(bps$start, bps$stop), col = 2, lty = 2, lwd = 2)
```

### Data processing of MED raw files

`YEAB` have some functions to process raw data from MED operant boxes. By now, the only function available and documented is called `read_med`. To used, the raw data should have the format `event.time`, and stored in one variable (for example, `C`). I have only tested this function with raw data files with 5 columns, but it should work for any number of columns. 

For testing it, I included a raw data file from an actual experiment.

```r
# read raw data from MED
data("fi60_raw_from_med")
# see first 10 lines
head(fi60_raw_from_med, 10)
# now write the data as txt or any extension
writeLines(fi60_raw_from_med, "fi60_raw.txt")
file_name <- "fi60_raw.txt"
path_to_save <- getwd() # change to something like "data/processed/"
fi60_processed <- read_med(fname = file_name, save_file = TRUE, path_save = path_to_save, col_r = "C:", out = TRUE)
head(fi60_processed)
```

The final line should prompt the following:

```csv
   time event
17   39    12
18   70    12
19  155    11
20  272    11
21  307    11
22  377    12
```