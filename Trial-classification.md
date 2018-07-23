The *classification* directory contains functions used to train and test a linear SVM classifier on single-trial features extracted using the code in *trialfeatures*, and labelled as good/bad trials (ground truth, e.g. visual rejection).

The code here uses the [LibSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvm/) and [LibLinear] (https://www.csie.ntu.edu.tw/~cjlin/liblinear/) implementations. The libraries are included in the folder. Make sure that the trial classification code is added to your path using `addpath(genpath))`.

# Quick startup

As a demo and to see what the code can do, use 

`run_classification_analysis`: This only requires a list of files containing features, output by the feature extraction code described [here](.\Features extraction), and a path to save results. It runs within-subject five-fold cross-validation (CV) and cross-subject leave-one-out CV and 5-fold CV, outputs results, and plots them.

# Structure 

The classification directory contains:
*  `get_svm_data`: function to select and concatenate certain metrics among the features extracted. 
                   We might want to test summary features, channel maxima, or across-time features 
                   separately. See function documentation for more details. This gets the features 
                   into classification-ready format.
* `run_classification_analysis`: wrapper script that extracts data and runs classification 
                                 analyses.

* **classification**: folder containing classification functions.
* **plotting**: folder containing plotting functions to visualize classification results.

# Classification functions

This folder contains classification functions that implement the LibSVM/LibLinear classifier.
All functions require as input a data matrix of *trials X features*, and a label vector.

**Options and defaults:**
Other options can be specified as name-value pairs (see each function's documentation). 
By default, the functions implement a linear L2 SVM with a box constraint of 1. Feature standardization is done based on the training set and classifier weights are not calculated unless required. Where kfold cross-validation are used, the default is to use 5 folds and a single cross-validation iteration.

**Outputs:**
The cross-validation functions described below output a `results` structure containing different metrics to assess classifier performance:
*  Accuracy (average, per fold, and error)
*  Confusion matrix (predicted vs observed labels)
*  Sensitivity and specificity
*  F1-score (harmonic mean of precision and recall, for each class and weighted)
*  Classifier weights and activation patterns based on weights (if requested)
*  Area under ROC curve (if requested, and only with LibSVM implementation)

**Functions:**

*  `svm_args`: class definition file, contains all arguments that can be customized, including 
               classifier type and cross-validation options. These can be specified as Name-Value 
               argument pairs in the other functions.
* `svm_train`: this function simply trains an SVM model on input data, and outputs the trained 
               model (LibLinear).
* `svm_decode_kfold`: this function performs stratified kfold cross-validation for model 
                      evaluation using random partitions. (Requires the statistics and machine 
                      learning toolbox; uses LibLinear). Can perform repeated CV iterations and 
                      save results for all in a vectorial structure.
* `svm_decode_kfold_libsvm`: this function performs the same as the previous function, but using 
                             the LibSVM implementation rather than LibLinear. This is useful if 
                             (1) we want to implement a nonlinear SVM, or (2) we want to calculate 
                             posterior probabilities from the SVM scores to obtain the area under 
                             the curve (AUROC).
* `svm_decode_holdout`: this function performs training and testing on different datasets provided 
                       by the user (hold-out cross-validation).

# Plotting functions

Three plotting functions are available, which help visualize the results obtained using the classification functions.

* `plot_classification results`: plots a structure containing results (including classifier 
                                 weights), as obtained from the cross-validation functions 
                                 described above. If the structure has several elements (i.e. is 
                                 non-scalar), all are plotted separately. A confusion matrix is 
                                 plotted on the left, with the classifier weights plotted on the right.
* `plot_loocv_classification_results`: this is designed for leave-one-out CV results, where 
                                       results for each left-out subject are stored as elements in 
                                       a non-scalar structure. Accuracy for each left-out subject 
                                       is plotted on the left, with specificity and sensitivity on 
                                       the right.
* `plot_confusion_matrices`: where results are stored in different files, this function will load 
                             the files and plot the confusion matrices in a single figure.
