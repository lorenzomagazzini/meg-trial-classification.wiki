# Trial classification: automatic detection of trials containing artefacts in MEG data

The [**meg-trial-classification**](https://github.com/lorenzomagazzini/meg-trial-classification) repository is a project in collaboration between [dianadima](https://github.com/dianadima/) and [lorenzomagazzini](https://github.com/lorenzomagazzini/).

The code was written for two purposes:

1. [Features extraction](https://github.com/lorenzomagazzini/meg-trial-classification/wiki/Features-extraction): extract informative summary statistics from epoched MEG data (directory [trialfeatures](https://github.com/lorenzomagazzini/meg-trial-classification/tree/master/trialfeatures));
2. [Classification](https://github.com/lorenzomagazzini/meg-trial-classification/wiki/Trial-classification): use these features as input to a Support Vector Machine (SVM) classifier, in order to automatically identify trials containing artefacts (directory [trialclassification](https://github.com/lorenzomagazzini/meg-trial-classification/tree/master/trialclassification)).

Example data are included in the [data](https://github.com/lorenzomagazzini/meg-trial-classification/tree/master/data) directory.

This code requires the [Fieldtrip toolbox](http://www.fieldtriptoolbox.org/) and was last tested with [FieldTrip version](ftp://ftp.fieldtriptoolbox.org/pub/fieldtrip/) _20180630_ in [MATLAB](https://www.mathworks.com/) _R2015a_.

The SVM classifier requires two libraries, [liblinear](https://github.com/cjlin1/liblinear) and [libsvm](https://github.com/cjlin1/libsvm), both included within this repository.