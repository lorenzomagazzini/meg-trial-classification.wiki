# Trial features extraction and visualisation code

## Overview

The code included in the [**trialfeatures**](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/trialfeatures) directory can be used to extract single-trial features from the data.

Let's consider the following dataset:

_Figure 1_
![sub-cdf023_task-resteyesopen_epoch-labels](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/raw/master/data/traindata/figures/sub-cdf023_task-resteyesopen_epoch-labels.png)

Fiure 1 illustrates 150 consecutive trials of 2 s duration each (from file `sub-cdf023_task-resteyesopen_meg-epoched.mat` in [data/traindata](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/data/traindata)). Trials plotted within red boxes are labelled as containing artifacts. For each trial, the data from multiple channels is demeaned and overlaid, highlighting artifacts such as blinks which result in large deviations from the mean. (Artifacts from muscle activity would be equally easy to spot in the high-pass filtered data).

In order to distinguish trials containing artifacts (i.e. _to reject_) from "clean" trials (i.e. _to accept_ for further analyses), we can calculate a number of different summary statistics, e.g., variance, kurtosis, correlation, etc., both within and between channels (or channel pairs).

Let's consider the within-channel variance:

_Figure 2_
![example_log-within-channel-variance.png](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/raw/master/data/trainfeatures/figures/example_log-within-channel-variance.png)

Figure 2 illustrates the variance of the signal measured by each channel (on the x axis) in each trial (on the y axis). Although the variance of the time-series is generally higher for some channel groups than others (vertical "stripes"), differences in variance are observed also among trials (horizontal "stripes" or "blobs"). Presumably, the latter difference reflects, at least to some extent, the presence of artifactual signals in some of the trials (as illustrated in Figure 1).

Let's compare the two trial classes:

_Figure 3_
![example_var-avg-(wthn)-V-var-max-(wthn).png](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/blob/master/data/trainfeatures/figures/example_var-avg-(wthn)-V-var-max-(wthn).png)

Figure 3 illustrates the distribution of within-channel variance between trials _to accept_ (in green) and trials _to reject_ (in red). For dimensionality-reduction purposes, we can calculate either the maximum or the average variance across channels, which reduces our data from a NTrials x NChannels x NSamples matrix to a NTrials x 1 array. We call this a "_feature_", and we will use it for automatic [trial classification](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Trial-classification).

...

_NOTE:_ The colour maps used in some of these figures were generated using [cmocean for MATLAB](https://uk.mathworks.com/matlabcentral/fileexchange/57773-cmocean-perceptually-uniform-colormaps). More information [here](https://matplotlib.org/cmocean/) and on [GitHub](https://github.com/matplotlib/cmocean).

## Directory explained

### [**trialfeatures**](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/trialfeatures)

**Scripts for features extraction and visualisation:**
* `run_extract_trialfeatures`. Reads in the data (from [data/traindata](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/data/traindata)) and performs basic preprocessing (low-pass or high-pass filtering, optional). Then loads the trial labels (from [data/trainlabels](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/data/trainlabels)) before calling either function `extract_trialfeatures` or function `extract_trialfeatures_sw`, both of which are [explained below](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Features-extraction#featuresextraction).
* `visualise_trialfeatures`. Plots figures for visualisation and comparison of the extracted features, as [illustrated above](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Features-extraction#overview).

_NOTE:_ Before running the code, make sure to [add the entire path including subdirectories](mathworks.com/help/matlab/ref/addpath.html), i.e. using `addpath(genpath())`.


## Subdirectories explained

### [featuresextraction](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/trialfeatures/featuresextraction)

Functions for extracting trial features. A more detailed description is included in each function's help. All functions support the sliding-window approach [described above](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Features-extraction#overview).

**Feature extraction functions:**
* `extract_trialfeatures`. Calls the individual feature-extraction functions included in this list (below) and returns the resulting summary metrics in separate fields of a Matlab structure.
* `get_btwn_chan_correlation`. Calculates the correlation coefficient between two vectors, where the elements in each vector are values sampled across channels at two different timepoints. The correlation coefficients are calculated for each pair of timepoints and then averaged.
* `get_wthn_chan_correlation`. Calculates the correlation coefficient between two vectors, where the elements in each vector are values sampled over time in two different channels. The correlation coefficients are calculated for each pair of channels and then averaged.
* `get_btwn_chan_kurtosis`. Calculates kurtosis across channels, separately for each timepoint.
* `get_wthn_chan_kurtosis`. Calculates kurtosis over time, separately for each channel.
* `get_btwn_chan_variance`. Calculates variance across channels, separately for each timepoint.
* `get_wthn_chan_variance`. Calculates variance over time, separately for each channel.

---

### [plotting](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/trialfeatures/plotting)

Functions for visualising trial features. A more detailed description is included in each function's help.

**Plotting functions:**
* `plot_featurepairs`. Draws a figure to compare features pairwise with scatter plots in which accepted and rejected trials are marked with different colours. The input structure "features" is the output of `extract_trialfeatures`.
* `plot_mds_features`. Draws a figure to visualise features with Matlab's multi-dimensional scaling function. The input structure "features" is the output of `extract_trialfeatures`.
* `plot_metric_comparison`. Draws a figure to visualise two features and compare the distribution of accepted and rejected trials.
* `plot_metric_histogram`. Plots the histogram distribution of a single feature, comparing accepted and rejected trials.
* `get_featurepairs`. Called by `plot_featurepairs`.

---

### [slidingwindow](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/trialfeatures/slidingwindow)

Functions and scripts implementing the sliding-window approach [described above](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Features-extraction#overview).

**Sliding window functions:**
* `extract_trialfeatures_sw`. Calls the individual [feature-extraction functions](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Features-extraction#featuresextraction) using the sliding-window approach.
* `calculate_sliding_window_metric`. Called by `extract_trialfeatures_sw`. Wraps around the individual feature-extraction functions using the sliding-window approach.

---

### [workinprogress](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/trialfeatures/workinprogress)

Mostly messy, incomplete or inefficient code which for some reason is worth keeping and doesn't make it into the "deprecated" directory.

**Feature extraction functions:**
* `get_hurst_exponent`. Doesn't seem to work particularly well.
* `get_trial_deviation`. Requires more thinking.

**Scripts:**
* `deprecated_trialfeatures`. Script with old, commented-out code for features extraction. Deprecated.
* `trialpower`. Script for extracting band-limited power. Requires more work in order for such metric to be used as feature.
* `trialwavelet`. Script for calculating Morlet's Wavelet time-frequency representation of trial time-series. Attempts to cluster the Wavelet coefficients (in this case log-transformed power values) around K means. The idea is to test whether the histogram representations (i.e. the distribution of datapoints across the K means) differ between accepted and rejected trials.

---

### [deprecated](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/trialfeatures/deprecated)

Ignored directory.