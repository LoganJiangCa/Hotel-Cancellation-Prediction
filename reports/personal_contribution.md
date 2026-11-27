# Personal Contribution — Logan Jiang

## Role and scope

My contribution to the Hotel Booking Cancellation Prediction project focused on model comparison, chronological validation and error analysis. Dario Guo and I shared responsibility for the performance-comparison stage, documented in Sections 12–14 of the final notebook.

The team's prepared dataset contained 87,229 hotel bookings. I built on the shared data preparation and preprocessing pipeline to compare cancellation classifiers and recommend candidates for further tuning.

## Work delivered

### Model comparison and feature experiments

I compared eight algorithms across three feature versions, producing 24 combinations of models and features. The algorithms were Logistic Regression, SGD Logistic, Linear SVM, Random Forest, Extra Trees, Gaussian Naive Bayes, Histogram Gradient Boosting and a neural network (MLP).

The feature experiments compared the baseline features, removal of `is_domestic` while retaining `country`, and addition of estimated stay value (`adr × total_nights`). I consolidated the results so that the team could compare the models under the same evaluation design.

### Chronological validation and performance evaluation

I used five expanding-window folds within the training period. Each fold trained on earlier arrivals and evaluated a later period, keeping bookings with the same arrival date together. The full preprocessing and model pipeline was refitted within each training fold, so learned transformations used that fold's training data.

I compared mean ROC-AUC and variation across time folds, alongside precision, recall, F1 and Brier scores where probability predictions were available. Linear SVM was evaluated using its decision scores for ROC-AUC. The comparison used the project's seed of 67 where applicable.

### Feature importance and error analysis

I measured validation-set permutation importance using the decrease in ROC-AUC after shuffling each engineered feature, repeated five times. I also examined confusion matrices, false positives, false negatives and confidently incorrect predictions, including differences by hotel and market segment.

This analysis showed how the models traded false alarms against missed cancellations. It also supported interpreting the importance of overlapping country-related features and testing whether estimated stay value improved performance.

### Candidate-model selection

I compared validation error sets using Jaccard overlap and helped select four models for subsequent tuning. The shortlist considered ranking performance, interpretability and complementary error patterns.

| Shortlisted model | Mean chronological CV ROC-AUC | Reason for selection |
| --- | ---: | --- |
| Extra Trees V2 | 0.8170 | Highest mean CV ROC-AUC in the comparison |
| MLP V0 | 0.8130 | Strong ranking performance and a different error pattern from Extra Trees |
| Logistic Regression V1 | 0.7984 | Interpretable linear model with probability predictions |
| Histogram Gradient Boosting V2 | 0.7928 | Different error pattern and false-positive / false-negative trade-off |

Extra Trees and MLP had 56.2% overlap between their validation error sets, compared with 89.2% for Extra Trees and Random Forest. This helped justify retaining complementary candidates. Variation across time folds was substantial, so small differences in mean scores were interpreted cautiously.

These figures describe the comparison stage before subsequent tuning.

## Collaboration and handoff

The four-model shortlist provided the input for Antonin Laferrière-Mailfait's subsequent tuning, ensemble comparison, room-night forecasting and final evaluation work in Sections 15–18. The team's final Extra Trees–MLP ensemble achieved a test ROC-AUC of 0.8040. My documented contribution is the comparison, validation, interpretation and candidate-selection work that supported that stage.

## Code and contribution history

- The complete analysis is available in the final notebook, with my contribution concentrated in Sections 12–14. [Open the notebook](../notebooks/hotel_cancellation_prediction.ipynb).
- My original submission contains the model comparison and final shortlist. [View commit 8a8f517](https://github.com/AlessandroBoccanfuso/insy674-hotel-cancellation/commit/8a8f517a0b445c4d8da30edf7e00bde5cb524791).
- The project README records shared responsibilities and the full team results. [Read the project overview](../README.md).
