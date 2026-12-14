# Example: Cost-sensitive CART for ordered segments (class weights + ordinal penalties)

`Example_CART_test_train_validation_ordinal_penalties.Rmd` is a worked example of
fitting a **classification tree (CART, `rpart`)** to predict a household's
**vulnerability segment** from a short list of survey variables, where:

- the segments are **ordered** (rank 1 = most vulnerable … rank 4 = least), so
  predicting a segment two ranks away is worse than predicting the neighbouring one;
- some ranks are split into **sub-segments** (e.g. `R3.1` / `R3.2`), which are
  closer to each other than to any other rank;
- the classes are **imbalanced**, so an unweighted tree tends to ignore small segments.

The script handles all three through rpart's **loss matrix**, tunes the class
weights with a parallel grid search, and checks the chosen tree on a held-out
test set that is split by **survey cluster (PSU)**. Urban and rural are modelled
separately.

---

## What the example demonstrates

| Technique | Where | What it does |
|---|---|---|
| Rank-aware factor ordering | `order_segments()`, `rank_of()` | Orders levels by the number in the label (`R2 < R3.1 < R3.2 < R4.1 < R4.2`), not alphabetically, and pulls out the integer rank. |
| Ordinal loss matrix | `make_loss()` | Misclassification cost = (rank distance)^`power`; same-rank sub-segments cost `within`. Each row is multiplied by a class weight. |
| Row normalisation | `make_loss(normalize = TRUE)` | Each row of the ordinal pattern sums to 1, so **weights alone set class balance** and the pattern only sets near vs far misses. |
| PSU-grouped stratified split | `split_data()` | Whole clusters go to train *or* test (no leakage between neighbours), stratified by each PSU's most common segment. About 80/20. |
| Parallel weight grid search | `tune_one()`, `run_grid()` | For each weight vector, grow a deep tree, then score **every** cp on its prune path. Runs across cores with `furrr`. |
| Ordinal-aware metrics | `class_metrics()` | Per-class sensitivity/specificity, minimum sensitivity, balanced accuracy, plus **rank accuracy**, **share 2+ ranks off** and **rank MAE**. |
| Train vs test comparison | `compare_train_test()` | Side-by-side metrics for the final tree on train and held-out test. |
| Sensitivity analysis | `merge_u3()`, `merge_r()` | Collapses sub-segments (`R3.1`+`R3.2` → `R3.ALL`) to see how much error is only within a rank. |
| Full-data refit | Section 1.2 | Same procedure fit on all data, giving the tree you would deploy. |

### The loss matrix, concretely

For urban levels `U1, U2, U3.1, U3.2` (ranks 1, 2, 3, 3), with `power = 1`,
`within = 0.5`, `normalize = TRUE` and equal weights:

| true \ predicted | U1 | U2 | U3.1 | U3.2 |
|---|---|---|---|---|
| **U1**   | 0     | 0.200 | 0.400 | 0.400 |
| **U2**   | 0.333 | 0     | 0.333 | 0.333 |
| **U3.1** | 0.571 | 0.286 | 0     | 0.143 |
| **U3.2** | 0.571 | 0.286 | 0.143 | 0     |

Rows are the true class and columns the predicted class, which is the
orientation `rpart` expects. A weight vector `w` then scales row *i* by `w[i]`,
so raising `w[i]` makes missing class *i* more expensive overall.

---

## Workflow

```
NN_mapped.rds
   │
   ├─ split by strata ──► urban / rural
   │
   ├─ 1.1  Train/test (per stratum)
   │     split_data()            PSU-grouped ~80/20 split
   │     make_loss()             fixed ordinal penalty (power, within)
   │     run_grid()              class-weight grid × every cp, scored on TRAIN
   │     filter(min_sens >= t)   keep settings where every class is found
   │     arrange(desc(rank_acc)) pick a row
   │     fit_final()             refit + prune on TRAIN
   │     compare_train_test()    report TRAIN vs TEST
   │     merge_*()               sub-segment sensitivity analysis
   │
   └─ 1.2  Full data (per stratum)
         same search and refit on all rows → deployable tree (in-sample metrics only)
```

Weight grids (the third class is the reference, fixed at 1):

- **Urban**, 4 classes: weights 0.25–3 in steps of 0.25 → 12 × 12 × 12 = **1,728** settings
- **Rural**, 5 classes: weights 0.25–2 in steps of 0.25 → 8⁴ = **4,096** settings

Each setting yields one row per cp on the prune path, so the results tables hold
tens of thousands of candidate trees.

---

## Requirements

R ≥ 4.1 with:

```r
install.packages("pacman")
pacman::p_load(dplyr, rpart, rpart.plot, caret, randomForest, data.table,
               ggplot2, gplots, tidyverse, readxl, corrplot, ranger, haven,
               readstata13, purrr, furrr)
```

The grid search uses all cores but one (`parallel::detectCores() - 1`). The
rural grid is the slow one.

## Input data

`../data/NN_mapped.rds` (relative to `scripts/`), one row per respondent, with:

| Column | Meaning |
|---|---|
| `segment_rank` | Outcome. Labels must start with letters then the rank, e.g. `U1-NN`, `U3.2-NN`, `R4.1-NN`. The integer after the letters is the vulnerability rank and the decimal is the sub-segment. |
| `strata` | `"urban"` or `"rural"`. |
| `v021` | Primary sampling unit (DHS cluster ID), used for the grouped split. |
| predictors | The variables named in `fml_urban` / `fml_rural` (household assets, WASH, housing materials, education, religion, health-care access barriers, etc.). |

The data is not included in the repository.

## Running it

Open the `.Rmd` in RStudio from the `scripts/` folder and **Knit**, or run the
chunks in order. The function chunk (1.1.1) must run before any model chunk.

Things you are expected to set by hand after looking at the tables:

- `pen_power`, `pen_within`: the ordinal penalty. This is a stated assumption, not tuned.
- The `min_sens` threshold in `best_urban` / `best_rural`.
- Which row of `best_*` becomes `pick_*`.

## Outputs

Written to the working directory (`scripts/`):

| File | Contents |
|---|---|
| `national_{urban,rural}_tree_train_test_weighted_ordinal_norm.rds` | Final tree fit on TRAIN |
| `national_{urban,rural}_tree_train_test_weighted_ordinal_norm_performance.csv` | Train vs test metrics |
| `national_{urban,rural}_tree_all_data_weighted_ordinal_norm.rds` | Tree fit on all data |
| `national_{urban,rural}_tree_all_data_weighted_ordinal_norm_performance.csv` | In-sample metrics on all data |

Reading a saved tree and classifying new data:

```r
tree <- readRDS("national_rural_tree_all_data_weighted_ordinal_norm.rds")
predict(tree, newdata = new_df, type = "class")
```

`new_df` must have the predictor columns with the same names and factor levels
as the training data.

---

## Metrics glossary

| Metric | Definition |
|---|---|
| `sens_<class>` / `spec_<class>` | One-vs-rest sensitivity / specificity |
| `min_sens` | Lowest sensitivity across classes (are *all* segments found?) |
| `mean_bal_acc` | Mean of per-class balanced accuracy |
| `accuracy` | Exact-segment accuracy |
| `rank_acc` | Share predicted at the correct **rank** (sub-segment ignored) |
| `off_2plus` | Share predicted 2 or more ranks away |
| `rank_mae` | Mean number of ranks between predicted and true |
| `xerror` | rpart 5-fold cross-validated relative error at that cp |

---

## Known limitations of this example

- **Selection uses training-set scores.** `tune_one()` scores each cp by
  predicting back onto the training data. That favours larger trees. The
  cross-validated `xerror` is recorded but not used for selection. The held-out
  test set gives the honest estimate. For a stricter design, select with
  cross-validated metrics or with a validation split inside TRAIN.
- **Section 1.2 metrics are in-sample** and will be optimistic.
- **The chosen row is set by hand** (`best_rural[80, ]`). If the data, grid or
  seed change, that index will point to a different model.
- **The `min_sens` thresholds differ by model** (0.8, 0.758, 0.77) and were set
  after looking at the results.
- Lines referring to `urban.kano` / `rural.kano` in section 1 come from a
  related Kano-state analysis. Remove them or load those objects before running.
