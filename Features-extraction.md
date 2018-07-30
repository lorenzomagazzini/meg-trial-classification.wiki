# Trial features extraction and visualisation code

This wiki page assumes that the reader has at least some basic knowledge of what MEG recordings are, and why they can be contaminated by artifacts.

Table of Contents:

[1. Overview](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Features-extraction#overview)

[2. The sliding-window approach](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Features-extraction#the-sliding-window-approach)

[3. Directory explained](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Features-extraction#directory-explained)

[4. Sub-directories explained](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Features-extraction#sub-directories-explained)

---

## Overview

The code included in the [**trialfeatures**](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/trialfeatures) directory can be used to extract single-trial features from the data.

Let's consider the following example dataset:

_Figure 1_
![sub-cdf023_task-resteyesopen_epoch-labels](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/raw/master/data/traindata/figures/sub-cdf023_task-resteyesopen_epoch-labels.png)

_NOTE: The colour map in this figure was generated using [cmocean for MATLAB](https://uk.mathworks.com/matlabcentral/fileexchange/57773-cmocean-perceptually-uniform-colormaps). More information [here](https://matplotlib.org/cmocean/) and on [GitHub](https://github.com/matplotlib/cmocean)._

Fiure 1 illustrates the data from a continuous MEG recording, epoched into 150 consecutive trials of 2 s duration each (file `sub-cdf023_task-resteyesopen_meg-epoched.mat` (in [data/traindata](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/data/traindata)). The amplitude of the signal in each trial epoch is plotted on the y axis, with time on the x axis.. The signal, measured by multiple MEG channels, is demeaned and overlaid in order to highlight physiological artifacts such as eye blinks, which result in large deviations from the mean. Artifacts from muscle activity would be equally easy to spot by high-pass filtering the data first.  Trials labelled as containing artifacts are plotted within boxes in red

In order to distinguish trials containing artifacts (i.e. _trials to reject_) from "clean" ones (i.e. _trials to accept_), we can calculate a number of different statistics, e.g., variance, kurtosis, correlation, etc., both within and between channels (or channel pairs).

Let's consider the within-channel variance:

_Figure 2_
![example_log-within-channel-variance.png](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/raw/master/data/trainfeatures/figures/example_log-within-channel-variance.png)

Figure 2 illustrates the variance of the signal measured by each channel (on the x axis) in each trial (on the y axis). Although the variance of the time-series is generally higher for some channel groups than others (vertical "stripes"), differences in variance are observed also among trials (horizontal "stripes" or "blobs"). Presumably, the latter difference reflects, at least to some extent, the presence of artifactual signals in some of the trials (as illustrated in Figure 1).

For dimensionality-reduction purposes, we can calculate either the maximum or the average variance across channels, which reduces our data from a NTrials x NChannels x NSamples matrix to a NTrials x 1 array. We call this a "_feature_", which we can use for automatic [trial classification](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Trial-classification) along with other features.

Let's compare the two trial classes:

_Figure 3_
![example_var-avg-(wthn)-V-var-max-(wthn).png](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/raw/master/data/trainfeatures/figures/example_var-avg-(wthn)-V-var-max-(wthn).png)

Figure 3 illustrates the distribution of within-channel variance, when averaging (bottom left panel) and when taking the max across channels (bottom right panel). The direct comparison (panel at the top) suggests that _trials to accept_ (in green) and _trials to reject_ (in red) differ in their within-channel variance (either max or avg across channels).

Neither of these two features, however, seems to fully discriminate between the two classes. The idea, therefore, is to extract a number of different features, which, when combined into a single machine-learning model, can discriminate between trials with sufficient accuracy.

Let's compare four simple features:

_Figure 4_

![example_var-hist.png](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/raw/master/data/trainfeatures/figures/example_var-hist.png)

Figure 4 illustrates the distribution of four features: avg & max within-channel variance and avg & max between-channel variance. In this example, the features are all highly correlated, but in principle one could look at the distribution between classes to choose which feature might be most discriminant and therefore worth including in a classification model.


## The sliding-window approach

As illustrated in Figure 1, artifacts can be short-lived, occupying only a fraction of the data points included in a trial epoch. This means that certain features can be less representative of these artifacts, when the metric is calculated (or averaged) over the entire duration of the trial.

One way-around is to calculate the statistic of interest (e.g., variance, correlation, etc.) over multiple, shorter, overlapping time-windows within the trial, i.e. using a "_sliding-window approach". For dimensionality-reduction purposes, the resulting NChannels x NWindows matrix of each trial can be summarised by selecting the sliding window with highest value of the statistic, if this is expected to maximise the difference between the two trial classes.

Let's compare the two approaches:

_Figure 5 - whole-trial approach_

![example_btwn-chan-corr-hist.png](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/raw/master/data/trainfeatures/figures/example_btwn-chan-corr-hist.png)

_Figure 6 - sliding-window approach_

![example_btwn-chan-corr-hist.png](https://gitlab.cubric.cf.ac.uk/c1465333/https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/raw/master/data/trainfeatures_slidingwindow/figures/example_btwn-chan-corr-hist.png)

Figure 5 illustrates the distribution of between-channel correlation coefficients (avg or max across channels). The same is illustrated in Figure 6, using the sliding-window approach, i.e. calculating the correlation for multiple time-windows within each trial and taking the maximum correlation across windows (instead of calculating a single coefficient for the whole trial epoch), before taking the avg/max across channels.

The comparison shows, for this specific feature, that the sliding-window approach results in less overlap between the two distributions, i.e. better discrimination between classes. It should be noticed, however, that this may not be the case for features in which the statistic of interest benefits from being calculated over larger portion of the trial. This is true for e.g., within-channel compared to within-channel kurtosis (see [sliding-window](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/blob/master/data/trainfeatures_slidingwindow/figures/example_kurt-hist.png), and compare also with [whole-trial](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/blob/master/data/trainfeatures/figures/example_kurt-hist.png) results).

--- 

## Directory explained

### [**trialfeatures**](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/trialfeatures)

**Scripts for features extraction and visualisation:**
* `run_extract_trialfeatures`. Reads in the data (from [data/traindata](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/data/traindata)) and performs basic preprocessing (low-pass or high-pass filtering, optional). Then loads the trial labels (from [data/trainlabels](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/data/trainlabels)) before calling either function `extract_trialfeatures` or function `extract_trialfeatures_sw`, both of which are [explained below](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Features-extraction#featuresextraction).
* `visualise_trialfeatures`. Plots figures for visualisation and comparison of the extracted features, as [illustrated above](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Features-extraction#overview).

_NOTE:_ Before running the code, make sure to [add the entire path including subdirectories](mathworks.com/help/matlab/ref/addpath.html), i.e. using `addpath(genpath())`.


## Sub-directories explained

### [featuresextraction](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/tree/master/trialfeatures/featuresextraction)

Functions for extracting trial features. A more detailed description is included in each function's help. All functions support the sliding-window approach [described above](https://gitlab.cubric.cf.ac.uk/c1465333/Trial-classification/wikis/Features-extraction#overview).

**Feature extraction functions:**
* `extract_trialfeatures`. Calls the individual feature-extraction functions included in this list (below) and returns the resulting summary metrics (features) in separate fields of a Matlab structure.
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