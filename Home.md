# Trial classification: automatic detection of trials containing artefacts in MEG data

[meg-trial-classification](https://github.com/lorenzomagazzini/meg-trial-classification) is a project in collaboration between [dianadima](https://github.com/dianadima/) and [lorenzomagazzini](https://github.com/lorenzomagazzini/).

The code in this repository can be used for two purposes

1. [Features extraction](https://github.com/lorenzomagazzini/meg-trial-classification/wiki/Features-extraction): extract informative summary statistics from epoched MEG data ("trial features")

2. [Classification](https://github.com/lorenzomagazzini/meg-trial-classification/wiki/Trial-classification): use the trial feature as input to a Support Vector Machine (SVM) classifier to automatically identify trials containing artefacts ("trial classification").

The code requires the [Fieldtrip toolbox](http://www.fieldtriptoolbox.org/) and was last tested with [FieldTrip version](ftp://ftp.fieldtriptoolbox.org/pub/fieldtrip/) **20180630** in [MATLAB](https://www.mathworks.com/) **R2015a**.

The SVM classifier requires two libraries, [liblinear](https://github.com/cjlin1/liblinear) and [libsvm](https://github.com/cjlin1/libsvm), both included within this repository.