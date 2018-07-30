# Trial classification: automatic detection of trials containing artefacts in MEG data

The code here is a project to detect informative features in MEG data (trial epochs) and use them as input to a Support Vector Machine (SVM) classifier in order to detect artefactual trials.

The pipeline currently includes 2 stages:

1. [Features extraction](.\Features extraction)
2. [Classification](.\Trial classification)

The code requires the [Fieldtrip toolbox](http://www.fieldtriptoolbox.org/) and was last tested with FieldTrip version [20180630](ftp://ftp.fieldtriptoolbox.org/pub/fieldtrip/) in MATLAB R2015a.
