The **classification** directory contains functions used to train and test a linear SVM classifier on single-trial features extracted using the code in *trialfeatures*, and labelled as good/bad trials (ground truth, e.g. visual rejection).

The code here uses the [LibSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvm/) and [LibLinear] (https://www.csie.ntu.edu.tw/~cjlin/liblinear/) implementations. The libraries are included in the folder. 

# Quick startup

As a demo /to see what the code can do, use 
`run_classification_analysis`.
This only requires a list of files containing features, output by the feature extraction code described [here](.\Features extraction), and a path to save results. It runs within-subject five-fold cross-validation (CV) and cross-subject leave-one-out CV and 5-fold CV, outputs results, and plots them.

# Structure 

The classification directory contains:
*  `get_svm_data`: function to select and concatenate certain metrics among the features extracted. 
                   We might want to test summary features, channel maxima, or across-time features 
                   separately. See function documentation for more details. This gets the features 
                   into classification-ready format.

