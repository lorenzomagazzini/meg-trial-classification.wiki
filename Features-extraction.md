## Subdirectories in trialfeatures

---

### feat_extract_func

For more information, see each function's help. All functions support the sliding-window approach (see above).

**Feature extraction functions:**
* `get_btwn_chan_correlation`
* `get_btwn_chan_kurtosis`
* `get_btwn_chan_variance`
* `get_wthn_chan_correlation`
* `get_wthn_chan_kurtosis`
* `get_wthn_chan_variance`

---

### workinprogress

Mostly messy, incomplete or inefficient code which for some reason is worth keeping and doesn't make it into the "deprecated" directory.

**Feature extraction functions:**
* `get_hurst_exponent`. Doesn't seem to work particularly well.
* `get_trial_deviation`. Requires more thinking.

**Scripts:**
* `trialpower`. Script for extracting band-limited power. Requires more work in order for such metric to be used as feature.
* `trialwavelet`. Script for calculating Morlet's Wavelet time-frequency representation of trial time-series. Attempts to cluster the Wavelet coefficients (in this case log-transformed power values) around K means. The idea is to test whether the histogram representations (i.e. the distribution of data points across the K means) differ between accepted and rejected trials.

---

### deprecated

Hidden content.