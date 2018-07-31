# Trial classification: automatic detection of trials containing artefacts in MEG data

The code contained within this repository is a project to extract informative summary statistics from epoched MEG data (trial features) and use them as input to a Support Vector Machine (SVM) classifier in order to automatically identify artefacts (trial classification).

The pipeline currently includes 2 stages:

1. [Features extraction](https://github.com/lorenzomagazzini/meg-trial-classification/wiki/Features-extraction)
2. [Classification](https://github.com/lorenzomagazzini/meg-trial-classification/wiki/Trial-classification)

The code requires the [Fieldtrip toolbox](http://www.fieldtriptoolbox.org/) and was last tested with [FieldTrip version](ftp://ftp.fieldtriptoolbox.org/pub/fieldtrip/) **20180630** in [MATLAB](https://www.mathworks.com/) **R2015a**.