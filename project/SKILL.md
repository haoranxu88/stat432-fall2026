---
name: rbf-svm-grouped-cv
description: Fit, tune, evaluate and interpret an RBF-kernel SVM classifier with leakage-safe preprocessing and grouped (e.g., time-batch) cross-validation. Use when classifying tabular numeric data where observations come in groups that must not be split across train and validation.
---

# RBF SVM with grouped cross-validation

Follow the six sections in order. Use Python with scikit-learn. If you cannot ask the user a question,
make the choice this file gives as the default, and list every such choice under "Assumptions" in the report.

Write the analysis as **two stages in one script**, selected by a command-line argument:

- `tune`: sections 2 and 3. Reads training rows only. Ends by saving the chosen settings to `chosen.json`.
- `test`: section 4. Reads `chosen.json`, refits, predicts the test rows, and saves the predictions to
  `test_predictions.csv`. Run it once. Tables, plots and the report are built from saved files, so fixing a
  plot never predicts the test rows again.

## 1. Inputs

- **Data path**: one table, one row per observation.
- **Response column**: the class label.
- **Feature columns**: numeric predictors. If the request does not list them, start from every numeric
  column except the response, the group, and the test indicator, then remove:
  - any column that is one-to-one with the response on the training rows (a recoded label);
  - row identifiers;
  - any column that would not be known when classifying a new observation (an experimental setting such
    as dose or concentration, an outcome, a date of labelling). When unsure, exclude it.

  List every excluded column and the reason in the report. Do not use excluded columns anywhere.
- **Group column** (optional): rows that belong together (batch, subject, site, day). A group is never
  split between training and validation.
- **Locked test indicator** (optional): a column or rule marking rows held out for the final test.
- **Output folder**: where the files in section 6 go.

## 2. Preparation

- [ ] **Split first.** Separate training and test rows before computing anything. With no test indicator:
  hold out whole groups if a group column exists (the latest groups if they are ordered in time), otherwise
  a stratified 80/20 split with seed 432.
- [ ] For the test rows, report only how many there are, per group. Everything else in this section and
  in section 3 uses training rows only.
- [ ] Report for the training rows: number of rows and features, missing values per column, and class
  counts overall and per group. Note any class that is missing from a group.
- [ ] Build one `Pipeline`: imputer (only if needed) → transform (only if needed) → `StandardScaler` →
  `SVC(kernel="rbf", break_ties=True, decision_function_shape="ovr")`. Never scale, transform or impute
  outside the pipeline. An RBF kernel uses Euclidean distance, so unscaled features with large units
  dominate it.
- [ ] **Why `break_ties=True`.** With more than two classes `SVC` votes over pairs of classes. By default a
  tied vote goes to the first tied class in label order, so predictions change if the classes are coded
  differently (numbers versus names). `break_ties=True` resolves ties by decision value and removes that
  dependence. Never leave it at the default.
- [ ] **Transform.** Compute skewness of each feature on the training rows. If more than 25% of features
  have |skewness| > 2, add a signed log, sign(x)·log(1 + |x|), as a pipeline step. It has no learned
  parameters. Apply it per column: for each column compare the largest |z| (after standardizing) before
  and after the transform; if the transform raises it above 10, leave that column untransformed. This
  happens in columns that are large and positive with a few negative values. Fix the list of transformed
  columns once, on all training rows, before any cross-validation, and report it.
- [ ] Missing values: if any feature has them, add `SimpleImputer(strategy="median")` as the first pipeline
  step. If more than 5% of a feature is missing, say so in the report. Never drop test rows.

## 3. Fitting and tuning

- [ ] **Folds.** Count the groups among the training rows. Group column present: `LeaveOneGroupOut` when
  there are at most 10 training groups, `GroupKFold(5)` otherwise. No group column:
  `StratifiedKFold(5, shuffle=True, random_state=432)`. Save the fold of every training row.
- [ ] **Score.** Macro-F1 when there are more than two classes or the classes are unbalanced, accuracy
  otherwise. Record accuracy as well. Compute the score in each fold, then the unweighted mean and the
  standard error across folds, SE = SD / √(number of folds). In every fold, test set and group, average F1
  over the classes present in the true labels of those rows.
- [ ] **Coarse grid.** log₂C ∈ {−5, −3, …, 9} and log₂γ ∈ {−10, −8, …, 4}, tuned jointly (64 cells).
- [ ] **Edge check.** Find the cell with the best mean score (exact ties: smallest γ, then smallest C). If
  it is on the lowest or highest evaluated value of C or γ, add two more values of that parameter beyond
  that edge at the coarse step (log₂ +2 and +4, or −2 and −4), across all evaluated values of the other
  parameter. At a corner, extend both. Fit only the new cells. Repeat, at most four rounds in total. If the
  best cell is still on an edge after four rounds, continue and say so in the report.
- [ ] **Refine.** Evaluate the eight cells one log₂ step around the best cell found so far.
- [ ] **Best cell**: the best mean score over all cells from every stage. This is the final model.
- [ ] **1-SE cell** (reported as an alternative, not used): among all cells whose mean is at least the best
  mean minus the best cell's SE, the smallest γ, then the smallest C. State whether it lies on the edge of
  the evaluated grid; if it does, say that it depends on where the grid stops.
- [ ] **Groups ordered in time.** If the test groups come after the training groups, leave-one-group-out is
  optimistic, because most held-out groups have training groups on both sides. Report the score of the
  fold that holds out the latest training group next to the mean, and say this in the report.
- [ ] **Heatmap.** Plot the mean score of the coarse and extension cells over (log₂γ, log₂C). Show the
  refinement cells in a second panel. Mark the best cell and the 1-SE cell.
- [ ] **Calibration for log loss** (still training rows only). Collect out-of-fold `decision_function`
  scores at the best cell, using the same folds, and fit a multinomial `LogisticRegression` on those scores.
  Save it with the chosen settings. This is a Platt-type calibration; `SVC(probability=True)` is deprecated.
- [ ] Save `chosen.json`: best cell, 1-SE cell, transformed columns, excluded columns.

## 4. Evaluation

- [ ] Refit the pipeline at the best cell on all training rows.
- [ ] Predict the test rows **once** and save the predictions. Do not change any setting afterwards.
- [ ] Report accuracy, macro-F1, the confusion matrix (rows true, columns predicted), and accuracy and
  macro-F1 per group in the test set.
- [ ] Report the difference between the CV score and the test score and say what it suggests.
- [ ] Report log loss from the calibrated probabilities, next to ln(number of classes), the value for a
  uniform guess. State that the probabilities come from the calibration, not from the SVM.

## 5. Interpretation

Write these in plain sentences, with the numbers from this fit.

- [ ] **C.** The SVM minimises hinge loss plus a ridge penalty, λ‖β‖² with λ = 1/(2C). Large C: few margin
  violations allowed, narrow margin, lower bias and higher variance. Small C: wide margin, smoother
  boundary. Say where the chosen C sits in the final evaluated grid and how flat the score is around it.
- [ ] **γ.** The kernel is K(x, x′) = exp(−γ‖x − x′‖²). Large γ: each training point influences only close
  neighbours, so the boundary is local and wiggly. Small γ: the boundary is smooth and close to linear.
  Compare the chosen γ with 1/p, where p is the number of features.
- [ ] **Support vectors.** Report their number and their share of the training rows, overall and per class.
  A large share means the classes overlap or γ is so large that the model memorises points.
- [ ] **Scores are not probabilities.** The decision value is a signed distance-like score.
- [ ] **Tied votes.** Report the share of test rows whose pairwise votes were tied. A large share means
  many rows fall where the model has no clear answer.
- [ ] Say which classes are confused and whether errors concentrate in particular groups.

## 6. Output checklist

Files to produce in the output folder:

- [ ] `svm_analysis.py` — the script with its `tune` and `test` stages.
- [ ] `folds.csv` — row ID (the 0-based row order of the data file if it has no ID column), train/test
  flag, fold ID (blank for test rows).
- [ ] `cv_results.csv` — one row per grid cell: log₂C, log₂γ, mean and SE of each score, stage (coarse,
  extension, refine).
- [ ] `cv_heatmap.png`.
- [ ] `chosen.json` and `test_predictions.csv`.
- [ ] `test_metrics.json` — best cell and 1-SE cell with their CV scores, grid extensions, test accuracy,
  test macro-F1, per-group test accuracy, log loss, number and share of support vectors, share of tied votes.
- [ ] `confusion_matrix.csv` (rows true, columns predicted) and `per_group_accuracy.csv` (test rows only).
- [ ] `report.md` — at most 700 words plus tables: inputs and assumptions, preparation decisions, tuning
  result, test result, interpretation.

Common mistakes to check for before finishing:

- Scaling or transforming before the split, or outside the pipeline.
- Random folds when a group column exists.
- A recoded label, an ID, or an experimental setting used as a feature.
- `SVC` left at `break_ties=False`, so results depend on how the classes are coded.
- Best cell on the edge of the grid, with no extension.
- Test rows used for tuning or for choosing the transform, or predicted again after a change.
- Accuracy reported alone on imbalanced data.
- SVM scores reported as probabilities.
