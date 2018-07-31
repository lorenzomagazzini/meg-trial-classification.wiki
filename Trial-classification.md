The [trialclassification](https://github.com/lorenzomagazzini/meg-trial-classification/tree/master/trialclassification) directory contains functions used to train and test a linear SVM classifier on single-trial features extracted using the code in [trialfeatures](https://github.com/lorenzomagazzini/meg-trial-classification/tree/master/trialfeatures), and labelled as good/bad trials (ground truth, e.g. visual rejection). 

The code here uses the [LibSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvm/) and [LibLinear](https://www.csie.ntu.edu.tw/~cjlin/liblinear/) implementations. The libraries are included in the repository. Make sure that the trial classification code is added to your path using `addpath(genpath())`.

# Quick startup

As a demo and to see what the code can do, use 

`run_classification_analysis`: This only requires a list of files containing features, output by the feature extraction code described in [Features extraction](https://github.com/lorenzomagazzini/meg-trial-classification/wiki/Features-extraction), and a path to save results. It runs within-subject five-fold cross-validation (CV) and cross-subject leave-one-out CV and 5-fold CV, outputs results, and plots them.

To run this on the example data provided (from the [data/trainfeatures](https://github.com/lorenzomagazzini/meg-trial-classification/tree/master/data/trainfeatures) directory):
`run_classification_analysis({'01features.mat','02features.mat'}, pwd)`

# Structure 

The [trialclassification](https://github.com/lorenzomagazzini/meg-trial-classification/tree/master/trialclassification) directory contains:
*  `get_svm_data`: function to select and concatenate certain metrics among the features extracted. We might want to test summary features, channel maxima, or across-time features 
separately. See function documentation for more details. This gets the features into classification-ready format.
* `run_classification_analysis`: wrapper script that extracts data and runs classification analyses.
* **classification**: directory containing classification functions.
* **plotting**: directory containing plotting functions to visualize classification results.
* **workinprogress**: directory with in-progress code.

## Classification functions

This directory contains classification functions that implement the LibSVM/LibLinear classifier.
All functions require as input a data matrix of *trials* X *features*, and a label vector.

**Options and defaults:**
Other options can be specified as name-value pairs (see each function's documentation). 
By default, the functions use a linear L2 SVM with a box constraint of 1. Feature standardization is done based on the training set and classifier weights are not output unless requested. Where kfold cross-validation is used, the default is to use 5 folds and a single cross-validation iteration.

**Outputs:**
The cross-validation functions below output a `results` structure containing different metrics to assess classifier performance:
*  Accuracy (average, per fold, and error)
*  Confusion matrix (predicted vs observed labels)
*  Sensitivity and specificity
*  F1-score (harmonic mean of precision and recall, for each class and weighted)
*  Classifier weights and activation patterns based on weights (if requested)
*  Area under ROC curve (if requested, and only with LibSVM implementation)

**Functions:**

* `svm_args`: class definition file, contains all arguments that can be customized, including classifier type and cross-validation options; called by the other functions.
* `svm_train`: this function simply trains an SVM on input data, and outputs the trained model (LibLinear).
* `svm_decode_kfold`: this function runs stratified kfold cross-validation for model evaluation using random partitions. (Requires the statistics and machine learning toolbox; uses LibLinear). Can run repeated CV iterations and save results for all in a non-scalar structure.
* `svm_decode_kfold_libsvm`: this function does the same, but using the LibSVM implementation rather than LibLinear. This is useful if (1) we want to use a nonlinear SVM, or (2) we want to calculate posterior probabilities from the SVM scores to obtain the area under the curve (AUROC).
* `svm_decode_holdout`: this function does training and testing on different datasets provided by the user (hold-out cross-validation).

## Plotting functions

Three plotting functions can help visualize results from the classification functions:

* `plot_classification results`: plots a structure containing results (including classifier weights), as output by the cross-validation functions described above. If the structure is non-scalar, all elements are plotted separately. A confusion matrix is plotted on the left, with the classifier weights plotted on the right.
* `plot_loocv_classification_results`: this plots leave-one-out CV results, where results for each left-out subject are stored as elements in a non-scalar structure. Accuracy for each left-out subject is plotted on the left, with specificity and sensitivity on the right.
* `plot_confusion_matrices`: where results are stored in different files, this function will load the files and plot the confusion matrices in a single figure.

## Work in progress

The goal is to eventually train a model capable of generalizing to previously unseen data (ground truth not known) with reliable accuracy.

Scripts in the *workinprogress* directory are unfinished/undocumented/untested code that runs
* recursive feature elimination: `RFE.m`
* recursive feature elimination with CV: `RFE_CV.m`
In these scripts, a classifier is run with the full feature set and the feature associated with the weakest weight is eliminated. The process is repeated with the remaining features, until only the pre-specified number of features are left.

# Example outputs

Confusion matrices obtained using different feature sets (data from 20 subjects, 5-fold cross-validation, sliding-window features): 
![kfold_sw_conmat](https://raw.githubusercontent.com/lorenzomagazzini/meg-trial-classification/master/trialclassification/kfold_sw_conmat.jpg)


