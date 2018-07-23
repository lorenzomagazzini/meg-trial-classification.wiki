# Trial classification: automatic detection of trials containing artefacts in MEG data

The code here is a project in progress to detect informative features in MEG trials and use them as input to a Support Vector Machine (SVM) classifier in order to detect artefactual trials. The scripts are written in Matlab (R2015a) and require the [Fieldtrip toolbox](http://www.fieldtriptoolbox.org/).
The pipeline currently includes 2 stages:

1. [Feature extraction](.\Features extraction)
2. [Classification](.\Trial classification)
 

