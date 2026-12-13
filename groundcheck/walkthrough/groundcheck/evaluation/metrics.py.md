# `groundcheck/evaluation/metrics.py`: how we score a fact-checker

## What this file is for
**Analogy.** The editor-in-chief has a pile of old drafts where the right verdict for every statement is known. A fact-checker labels them all. This file is the marking scheme: how to turn "here are your verdicts, here are the right ones" into a handful of numbers that say how good the checker is, and *in what way* it is good or bad.

**Technical.** Functions that compute a confusion matrix, per-label precision/recall/F1, macro-F1, accuracy, "flag" precision/recall, and calibration (reliability bins and ECE). They work on NumPy integer arrays because the bootstrap recomputes them about 1,000 times per run.

**Where it sits.** Used only by the evaluation runner (`runner.py`) and tests. It knows nothing about datasets or verifiers.

## ML concepts from first principles

### The confusion matrix
A table counting every (right answer, predicted answer) pair. Rows = gold (the human label), columns = prediction.

| gold \ pred | supported | contradicted | not enough info |
|---|---|---|---|
| supported | **correct** | false alarm (wrongly says contradicted) | false alarm |
| contradicted | **missed contradiction** | **correct** | … |
| not enough info | … | … | **correct** |

The diagonal is everything we got right. Every other metric is computed from this table.

### Precision and recall (per label)
Pick one label, say *contradicted*.
- **Precision** = of the claims we *called* contradicted, what fraction really were? = correct / column total.
  *Desk:* when this fact-checker shouts "wrong!", how often is it actually wrong?
- **Recall** = of the claims that *really* were contradicted, what fraction did we call contradicted? = correct / row total.
  *Desk:* of all the wrong statements in the drafts, how many did this checker catch?

They pull against each other. A checker that shouts "wrong!" at everything has perfect recall and terrible precision. One that only shouts when 100% sure has high precision and low recall.

### F1
The **harmonic mean** of precision and recall: `F1 = 2·P·R / (P + R)`. Why harmonic and not the ordinary average? The harmonic mean is dragged down by the smaller number: P = 1.0, R = 0.0 gives an ordinary average of 0.5 but F1 = 0. You cannot score well by being excellent at one and useless at the other.

### Macro-F1 (our headline)
Compute F1 for each of the three labels, then take the plain average. Every label counts equally, however rare. If a verifier ignores *contradicted* entirely, that label's F1 is 0 and pulls the average down by a third. (Micro or weighted averages would let the big *supported* class dominate.)

### Accuracy, and why it is not the headline
Accuracy = fraction of exact matches. On RAGTruth test 91% of sentences are *supported*, so a "checker" that always says supported gets 0.914 accuracy while catching nothing. We measured exactly this with the majority baseline in M1. This is the **base-rate problem**: with imbalanced labels, accuracy mostly measures the label distribution.

### Flag precision/recall (the product view)
The UI highlights claims that are *not* supported (red or yellow). So we also merge *contradicted* and *not enough info* into one "flag" class:
- flag precision: of the claims we highlight, how many deserved it (are our warnings trustworthy?);
- flag recall: of the claims that deserved a highlight, how many did we highlight (how many problems slip through?).

### Calibration and ECE
A verifier gives a confidence with each label. **Calibration** asks: when it says "80% sure", is it right about 80% of the time? We need this because the M4 cascade sends *low-confidence* claims to the expensive LLM judge; if confidence is meaningless, the cascade escalates the wrong claims.

How to measure it:
1. Put predictions into 10 bins by confidence: [0, 0.1), [0.1, 0.2), …, [0.9, 1.0].
2. In each bin compare the *average confidence* with the *actual accuracy*. Plotting these is a **reliability diagram**; perfect calibration is the diagonal.
3. **ECE** (expected calibration error) = average of |accuracy − confidence| over bins, weighted by how many predictions fall in each bin. 0 = perfectly calibrated.

Important trap, also measured in M1: ECE is *not* usefulness. The always-"supported" baseline (confidence 1.0) is right 91% of the time on RAGTruth, so its ECE is only 0.086, lower than word overlap's. Always read ECE next to macro-F1.

## Block by block

### Encoding labels as integers
```python
LABELS = tuple(Label)            # (SUPPORTED, CONTRADICTED, NOT_ENOUGH_INFO)
_INDEX = {label: i for ...}      # SUPPORTED -> 0, ...
def encode(labels): return np.array([_INDEX[l] for l in labels], dtype=np.int64)
```
NumPy arrays of small integers are fast to slice and compare. The order comes from the `Label` enum, which is why `test_schemas.py` pins that order.

`IntArray = NDArray[np.int64]` is a *type alias*: a short name for a long type hint, so signatures stay readable for mypy and humans.

### `confusion_matrix(gold, pred)`
```python
counts = np.bincount(gold * K + pred, minlength=K * K)
return counts.reshape(K, K)
```
The trick: with K = 3 labels, the pair (gold=1, pred=2) becomes the single number 1·3 + 2 = 5. Every pair maps to a unique number from 0 to 8. `np.bincount` counts how often each number occurs in one fast pass; `minlength=9` makes sure missing pairs count as 0 instead of shortening the array; `reshape(3, 3)` turns the 9 counts back into the grid (row-major, so position 5 is row 1, column 2). In C++ you would write a nested loop incrementing `cm[g][p]`; this is the vectorised version.

### `_safe_divide`
Precision for a label the verifier *never predicts* is 0/0. Python would raise; NumPy would give `nan` (not a number), which then poisons the macro average. We follow scikit-learn's `zero_division=0` convention: report 0. `np.divide(..., where=denominator > 0)` only divides where it is safe and leaves the pre-filled zeros elsewhere. **If removed:** the word-overlap baseline (which never predicts *contradicted*) would get `nan` macro-F1.

### `per_class(cm)`
- `np.diag(cm)`: true positives per label (the diagonal).
- `cm.sum(axis=0)`: column sums = how often each label was predicted.
- `cm.sum(axis=1)`: row sums = how often each label was the truth (the *support*).
Precision, recall, F1 follow directly from the definitions above.

### `accuracy`, `macro_f1`, `flag_scores`
Straight from the definitions. `flag_scores` builds two boolean arrays (`gold != supported`, `pred != supported`) and counts their overlap with `&` (element-wise AND).

### `reliability_bins` and `expected_calibration_error`
```python
index = np.minimum((confidence * n_bins).astype(np.int64), n_bins - 1)
```
Multiplying by 10 and truncating gives the bin number (0.83 → 8). Confidence 1.0 would give 10, one past the last bin, so `np.minimum(..., 9)` puts it in the last bin. **If removed:** a confidence of exactly 1.0 (the majority baseline always says 1.0) would vanish from every bin and ECE would be computed on nothing. `test_confidence_one_falls_in_the_last_bin` guards this.

## Tests (`tests/test_metrics.py`)
| Test | What it proves |
|---|---|
| `test_confusion_matrix_by_hand` | The bincount trick puts each pair in the right cell. |
| `test_per_class_by_hand` | Precision/recall/F1/accuracy on a 5-example case worked out on paper. |
| `test_matches_scikit_learn_on_random_data` | On 500 random labels, our numbers equal scikit-learn's (an independent implementation). |
| `test_never_predicted_class_scores_zero_not_nan` | The zero-division convention. |
| `test_flag_scores_treat_not_supported_as_positive` | Flag P/R by hand. |
| `test_ece_zero_when_confidence_matches_accuracy` | 10 predictions at 0.8, 8 right → ECE 0. |
| `test_ece_one_when_fully_confident_and_always_wrong` | The worst case → ECE 1. |
| `test_confidence_one_falls_in_the_last_bin` | The edge case above. |

## Why hand-written instead of scikit-learn?
Three reasons: I must be able to explain every line in an interview; the bootstrap needs these to be fast on index arrays; and scikit-learn has no ECE. scikit-learn is still used, as a dev-only dependency, to *check* our implementation.
