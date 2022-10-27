# Welcome to the YEAB wiki!

Yeab Ease the Analysis of Behavior (YEAB) is an R package that implements

1. Several metrics from information theory as the Kullback-Leibler divergence and Mutual information, for discrete as well as continuous variables.
1. Custom routines of Experimental Analysis of Behavior. For example, functions to process data from MED operant boxes.
1. Several common analysis, like fitting hyperbolic and exponential models to delay discounting tasks, fitting the biexponential model to IRTs from variable interval schedules, etc.

## Getting started

Install the package using devtools

```r
devtools::install_github('jealcalat/YEAB')
library(YEAB)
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

Chose 3 is recommended (don't update any package).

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
```

<div align="center">
 <img src="https://github.com/jealcalat/start_stop_peak_procedure/blob/main/peak_trial_with_start_stop.svg" width="450">
</div>

### Data processing of MED raw files

