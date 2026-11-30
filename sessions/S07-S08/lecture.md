# Lecture / slide outline
## S07 (90 minutes)
1. Generalisation: training fits parameters; validation selects models; test estimates final performance.
2. Leakage: fitting a scaler on all data exposes validation statistics. Target-derived features and future information are other examples.
3. K-fold: rotate validation folds; report mean and standard deviation (not a confidence interval).
4. Stratified folds preserve approximate class ratios. GroupKFold keeps related observations together. TimeSeriesSplit preserves temporal order; consider a gap for overlapping windows.
5. Pipeline: fit preprocessing only on each training fold, then transform its validation fold.
6. Metrics: accuracy can hide minority-class errors; precision = TP/(TP+FP), recall = TP/(TP+FN), F1 is their harmonic mean. Choose metrics before tuning.
7. Demonstration: compare cross-validation scores with an untouched test set. Do not select models using test results.
## S08 (90 minutes)
8. Parameters are learned; hyperparameters are chosen (e.g. logistic regression C, tree depth).
9. Grid search evaluates every listed combination; random search samples combinations. Match candidate and fold budgets for fair comparisons.
10. Four candidates × five folds = twenty CV fits per search, plus refit.
11. Inspect cv_results_: mean, spread, rank, fit time. A small score difference may not be meaningful.
12. Nested CV separates tuning and evaluation when a separate test set is impractical.
13. Permutation importance measures the decrease in a chosen score after shuffling a feature; it is model- and dataset-dependent, not causal.
14. Correlated predictors can substitute for each other and obscure individual importance. Consider grouped permutation and domain knowledge.
15. Exit: justify split, metric, search budget, and one limitation.
