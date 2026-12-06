# Chapter 15: Feature Selection and Dimensionality Reduction

## Or: The Most Expensive 0.91 Ever Measured

A semiconductor fab—a factory turning silicon wafers into microchips—ran about ninety wafer lots a month. Each lot carried roughly $1.2 million of product by the time it reached the back half of the line. What kept everyone in the building awake was a yield excursion: a drifting machine quietly ruining batch after batch of chips before anyone caught it on final electrical testing three weeks later.

The factory was wired with sensors everywhere. Roughly two hundred sensor channels tracked the etch and deposition tools: chamber pressure, radio-frequency power, gas flows, electrode temperature, endpoint signal. To feed a machine learning model, the data team did what Chapter 14 teaches you to do: they summarized every sensor's trace per processing step with about twenty statistics—mean, standard deviation, slope, range, time above threshold. Two hundred channels times twenty statistics left them with roughly 4,000 columns describing every wafer lot.

Their historical table held fourteen months of production: 1,200 lots in total. Seventy-two of those lots had suffered a confirmed excursion, so the team had real labels for what went wrong, at a base rate of six percent (six out of every hundred lots went bad).

Pause and look at the shape of that table: **4,000 columns, 1,200 rows, and only 72 bad lots.** More than three times as many columns as rows. Before you can train a useful model on a table like that, you have to cut it down to a size the data can actually support.

To cut 4,000 columns down to something manageable, the team ranked every column using something called a "univariate F-score", where you grade each column on its own by how far the bad lots' average sits from the healthy lots' average relative to the spread inside each group, ignoring every other column (in this case, scoring all 4,000 sensor summaries one by one). They kept the top 50 columns, trained a gradient-boosted tree model, and checked it with ten-fold cross-validation.

**0.91 AUC** (a ranking score from 0.5 to 1.0 measuring how reliably the model scores a random bad lot above a random healthy lot, where 0.5 is a coin flip and 1.0 is perfect separation).

That 0.91 got the project funded, staffed, and pushed to the factory floor. The team tuned the alert threshold to catch excursions early, since early detection was the whole reason for building the system.

In its first production quarter, across 270 lots, the model flagged 124 for rework hold. Eleven of those 124 actually had an excursion. The other 113 were perfectly healthy lots pulled off the line while engineers re-ran metrology—re-measuring the wafers on specialized inspection tools—and argued over whether to release them.

Each unnecessary hold cost cycle time, a metrology queue slot, and an idle machine someone else needed. The fab priced a hold at roughly $36,000 a lot. One hundred thirteen false alarms came to $4.1 million in a single quarter.

The bug happened before cross-validation even started. The team picked the top 50 columns using the labels of *all 1,200 lots*, and only then ran ten-fold cross-validation on those 50 columns. Every fold's "held-out" validation rows had already voted on which columns survived. The model was tested on rows it had not trained on, using columns hand-picked to look predictive on those exact rows.

An everyday thought experiment shows how big that illusion can get. Hand 4,000 people a fair coin and have each person flip it 20 times. Purely by luck, a handful of people will flip 16 or 17 heads. If you pick the top 50 "best coin flippers" and grade them using the exact same 20 flips, you will conclude you discovered fifty gifted coin flippers. Hand them a fresh coin tomorrow and they all drop back to 50 percent.

The math on the fab's 1,200 rows works the same way. For a column of pure random noise with zero relationship to excursions, its sample correlation with the target still wobbles by a standard error of about 1/√1199, or 0.029. Draw 4,000 independent noise columns and the largest absolute correlation lands around 0.11—roughly 3.7 standard deviations from zero—from nothing but chance. Real sensor columns move together in groups, so they behave like fewer independent draws than 4,000 separate coins, which narrows the tail somewhat, but picking the top 50 out of 4,000 still sweeps up a pile of lucky noise that has been pre-screened to match your validation rows.

When someone moved the top-50 selection *inside* the cross-validation loop—so each fold picked its own 50 columns using only that fold's training rows—the exact same pipeline scored **0.66 AUC**. That was always the model's real performance.

During the postmortem, a process engineer who had worked on the floor for eleven years pointed at a paper control chart taped to a pillar near the etch bay. The chart tracked the within-lot variation of chamber pressure during the main etch step, per chamber, compared against that chamber's own trailing twenty-lot baseline. He had watched it by eye for years because a drifting chamber gets noisy before it drifts out of spec.

The team turned that intuition into two features built the Chapter 14 way—current spread divided by the chamber's recent baseline—and combined them with seven columns that survived an honest nested selection. Nine real sensor columns total, scoring **0.74 AUC**.

Before landing on those nine columns, they had also tested another common way to shrink 4,000 columns: compressing all 4,000 sensor measurements into 40 blended mathematical summaries using PCA (principal component analysis, which Section 15.3 walks through from scratch). That 40-column compressed model scored **0.71 AUC**, nearly matching the nine hand-built columns. The fab scrapped it anyway. Whenever the model flagged a lot, the floor team always asked the same question—*which chamber, which step?*—and a compressed model answers with a weighted blend of 4,000 measurements spread across the whole factory. Nobody can walk over to "Component 14" with a wrench.

---

Chapter 14 gave you the machinery to create features, and using it almost always leaves you with more columns than your data or your operations team can support. This chapter is about getting that wide table back down to something an ML model can genuinely learn from and your team can run in production.

There are two ways to shrink a wide table, and teams constantly confuse them:

- **Feature selection** keeps a subset of your original columns and discards the rest (in the fab, nine named sensor columns a technician can walk to). Every surviving column keeps its original meaning: `chamber_7_pressure_std_vs_baseline` still points straight at chamber 7.
- **Dimensionality reduction** replaces your original columns with a smaller number of newly constructed blends (the fab's 40 summary components). Each blended column can pack more statistical information than any single original column, at the cost of losing direct human meaning.

Picking between them starts with a practical question: once the model outputs a score, who acts on it, and do they need to know *which input* triggered it?

---

## 15.1 The Curse of Dimensionality: Implications and Solutions

When teams have too many columns for the rows they collected, the trouble usually gets lumped under something called the "curse of dimensionality", where adding more columns relative to rows spreads data thin, makes distances stop separating points, lets noise mimic signal, and causes models to overfit (in the fab's case, 4,000 columns on 1,200 rows with 72 bad lots). That single label hides four different failure modes. Knowing which one is hurting your table tells you which fix actually works.

**Sample sparsity.** Adding columns multiplies the volume of the space your data lives in. Imagine placing 10 evenly spaced dots along a 1-foot ruler: every spot on the ruler sits close to a dot. Now build a 1-foot square (2 dimensions) with the same spacing: you need `10 × 10 = 100` dots. In a 1-foot cube (3 dimensions), you need 1,000. At 20 dimensions, keeping that same coverage requires `10^20` rows—more rows than grains of sand on Earth. Any method that relies on finding nearby examples (k-nearest-neighbors, kernel density estimation, local regression) starves in high dimensions because almost every point sits alone in empty space.

**Distance concentration.** As you add independent columns, the distances between pairs of rows start looking alike. Picture two customers who actually differ on age and income, plus 500 columns of random survey noise. When you compute straight-line distance across all 502 columns, the 500 noise columns drown out the 2 real ones. The nearest neighbor and the farthest row end up nearly the same distance away, so "closest" stops meaning anything. Chapter 11 raised this same mechanism for distance-based outlier detection. The saving grace is that this collapse depends on *independent* columns: 4,000 correlated sensors bolted onto the same machine do not behave like 4,000 independent axes, which is why compression can work at all.

**Multiple comparisons in selection.** Every candidate column you test against your target is another coin flip in the fab's 4,000-coin experiment. Test 10 columns and the best noise column barely stands out. Test 4,000 columns and dozens of pure-noise columns will correlate with your target by luck alone. When you select the winners using the same rows you later score on, you bake that luck straight into your evaluation metric.

**Estimator variance (more unknowns than equations).** Think back to school algebra: if you have 2 equations and 5 unknowns (`a + b + c + d + e = 10`), infinitely many combinations fit those two equations perfectly, and almost all of them fail on the third equation. Linear regression hits the exact same wall once your feature count `p` reaches your row count `n` (specifically `p >= n` once you include an intercept). Even before `p` reaches `n`, as columns approach rows, ordinary unregularized models fit tiny wiggles in the training data and swing wildly on new rows. Regularization—penalizing large weights—stops being a nice-to-have and becomes mandatory.

Why do real datasets with hundreds or thousands of columns ever work, then? Because of something called **intrinsic dimension**, which counts how many truly independent factors the data varies along, as opposed to how many columns happen to sit in your table. Suppose your table records a person's height in inches, height in centimeters, arm span, and shoe size. You have four columns (ambient dimension = 4), yet all four move together because they mostly measure one underlying quantity: how big the person is (intrinsic dimension ≈ 1). The fab's 4,000 sensor columns were similarly tied together by physics and machine recipes—far fewer than 4,000 independent dials were actually turning. The gap between your column count and your intrinsic dimension is the slack every method in this chapter exploits.

High column counts are not automatically fatal. A strongly regularized linear model over a million sparse word-count columns (where most entries in each row are zero and you have hundreds of thousands of rows) behaves cleanly every day in search and spam filtering. High dimension bites hardest in the fab's regime: modest row counts, rare positives, dense noisy columns, and careless selection.

Beneath the math sits the operational reality from Chapter 14. Every column you ship is an upstream query that can fail, a schema that can drift, and a serving cost you pay on every prediction. Cutting 400 columns down to 25 removes 375 future outages even if your AUC stays flat.

---

## 15.2 Filter, Wrapper, and Embedded Selection Methods

When you want to keep original, human-readable columns, feature-selection tools fall into three families based on **how much the selector knows about the ML model you plan to train**:

- **Filters** know nothing about your ML model. They grade each column against the target on its own using a fast statistical score and keep the top `k` (the fab's top-50 F-score cut was a filter).
- **Wrappers** treat your ML model as a black box. They train and score the model repeatedly on different candidate subsets of columns and keep whichever subset scores best.
- **Embedded methods** build selection directly into the model's own training algorithm, shrinking weak columns to zero weight or ignoring them while fitting.

### Filters

A filter computes one score per column against the target, sorts from highest to lowest, and cuts at a threshold. Common scores are Pearson or Spearman correlation for numeric targets, the ANOVA F-statistic (`f_classif`) or mutual information (`mutual_info_classif`) for classification, and chi-squared (`chi2`) for non-negative counts or binary flags against a categorical target.

```python
from sklearn.feature_selection import SelectKBest, f_classif, mutual_info_classif

# Compares class means only; misses patterns where group averages match
sel_f = SelectKBest(f_classif, k=200)

# Captures nonlinear relationships via nearest neighbors; set random_state
sel_mi = SelectKBest(
    lambda X, y: mutual_info_classif(X, y, random_state=0),
    k=200,
)
```

Filters exist because they are fast. Trimming 4,000 columns down to 300 with a filter takes seconds and turns a week-long wrapper run into an afternoon. Before trusting a filter, understand its two blind spots.

**Filters are blind to interactions.** Because a filter looks at one column at a time, it throws away columns that only matter when paired with another column. Take a trivial coffee-shop example: suppose you want to predict `buys_coffee` from two columns, `is_commuter` and `is_weekend`. Commuters buy coffee on weekdays (`is_commuter=1, is_weekend=0`) and tourists buy coffee on weekends (`is_commuter=0, is_weekend=1`). Look at `is_commuter` by itself: half of commuters buy coffee (weekdays) and half of non-commuters buy coffee (weekends)—exact 50/50 split, zero correlation with the target. Look at `is_weekend` by itself: 50 percent of weekday rows buy coffee and 50 percent of weekend rows buy coffee—zero correlation again. A univariate filter scores *both* columns at zero and drops them, even though together they predict 100 percent of sales. Real production versions look like a sensor reading that only signals trouble when a specific recipe is running, or a transaction size that only screams fraud on a newly created account. If interactions drive your domain, use a filter only as a coarse pre-screen with a generous `k`, or skip straight to tree-based or wrapper methods.

**Filters are blind to redundancy.** Suppose you are predicting house prices and your table includes six columns: `square_feet`, `square_meters`, `heated_sqft`, `lot_sqft`, `num_rooms`, and `school_rating`. All five size columns correlate strongly with price—maybe 0.80 to 0.85 each—while `school_rating` correlates at 0.55. Ask `SelectKBest(..., k=5)` for the top five columns and it happily hands you five copies of house size while throwing away `school_rating`. You spent your entire five-feature budget measuring one fact five times. On the fab's 4,000 sensor summaries, top-50 univariate filtering did the exact same thing, grabbing twenty near-identical statistics from the same sensor trace. To avoid this, deduplicate correlated clusters (Section 15.6) before or alongside filtering.

Two quick traps with specific scikit-learn filters. First, `chi2` expects non-negative counts or frequencies: passing standardized data (which contains negative numbers) raises a `ValueError`, and shifting continuous measurements into `[0, 1]` just to make `chi2` run produces questionable rankings because the test assumes frequency tables. Second, `VarianceThreshold(threshold=0.0)` is not a real feature selector, because variance depends on units—income in dollars has huge variance and a `[0, 1]` probability has tiny variance regardless of usefulness. Use `VarianceThreshold` strictly as a data-cleaning check to drop constant or near-constant dead columns.

### Wrappers

A wrapper scores subsets of columns by actually training and cross-validating your model. **Recursive feature elimination** (`RFECV`) trains the model on all columns, drops the weakest slice according to the model's weights or importances, and repeats until cross-validated performance stops improving. **Sequential feature selection** (`SequentialFeatureSelector`) builds a subset greedily, adding (forward) or removing (backward) one column per step based on cross-validated score.

Because linear models rank features by coefficient size—and coefficient size depends on units (Chapter 12)—always scale inside the estimator you hand to `RFECV`:

```python
from sklearn.feature_selection import RFECV
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import StratifiedKFold
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

pipe = Pipeline([
    ("scale", StandardScaler()),
    ("model", LogisticRegression(max_iter=1000)),
])
sel = RFECV(
    estimator=pipe,
    step=0.1,                                  # drop 10% per round
    cv=StratifiedKFold(5, shuffle=True, random_state=0),
    scoring="roc_auc",
    min_features_to_select=5,
    importance_getter="named_steps.model.coef_",
)
```

Wrappers score subsets directly against the metric you actually care about and naturally catch interactions and redundancy, since dropping a redundant copy barely moves the score while keeping a complementary column helps. Their first cost is compute. `RFECV` with `step=0.1` finishes in roughly ten rounds, whereas forward sequential selection evaluates about `k · p` cross-validated fits to pick `k` features (and `p² / 2` to walk all `p` columns). On 4,000 columns, picking just 20 features takes nearly 80,000 cross-validated fits—which is why teams trim with a filter or correlation clustering first.

Their second cost is overfitting the search itself. Trying thousands of feature subsets against one cross-validation split will eventually stumble onto a subset that flatters those folds by chance. Treat a wrapper's internal CV score as a tuning signal, never as your final performance report. Also remember that a wrapper inherits its estimator's quirks: driving `RFECV` with gradient-boosting gain importance pulls toward high-cardinality columns for the same reason Chapter 14.6 warned about.

### Embedded methods

Embedded methods perform selection inside the model fit itself. The classic tool is something called "L1 regularization", better known as the "lasso", where you add a penalty proportional to the sum of the absolute sizes of the model's weights (`|w₁| + |w₂| + ...`). Unlike L2 regularization (ridge), which shrinks weak weights close to zero without quite reaching it, the sharp corner of the absolute-value penalty pushes weak weights all the way to *exact zero*, kicking those columns out of the model automatically.

```python
from sklearn.linear_model import LogisticRegressionCV
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

l1_pipe = Pipeline([
    ("scale", StandardScaler()),
    ("model", LogisticRegressionCV(
        l1_ratios=(1.0,), solver="saga", Cs=20,
        scoring="roc_auc", max_iter=5000, cv=5,
    )),
])
```

Before relying on the lasso, check four practical behaviors:

- **Standardize first.** Because the penalty shrinks raw coefficient magnitudes, measuring distance in feet instead of miles makes its weight 5,280 times smaller and lets it dodge the penalty. Putting `StandardScaler()` inside the pipeline is mandatory.
- **Correlated groups trigger a coin flip.** Hand the lasso `square_feet` and `square_meters` and it assigns all the weight to one and zeros out the other. Resample the data slightly and it flips to the other one. Never read a zero lasso weight as proof that a column is useless.
- **Row-count ceiling when `p > n`.** With an intercept, an L1 linear model can keep at most `n - 1` nonzero features (you cannot solve for more independent nonzero weights than you have data rows). On 4,000 columns and 1,200 rows, loosening the penalty still stops before 1,200 columns.
- **Elastic net stabilizes groups.** Mixing L1 and L2 penalties—for example `l1_ratios=(0.2, 0.5, 0.8)` in `LogisticRegressionCV`, or `ElasticNetCV` for regression—lets correlated columns share weight instead of fighting over who survives. You keep a slightly larger set in exchange for much steadier behavior across retrains.

Tree ensembles work as embedded selectors through `SelectFromModel(model, threshold="median")`, carrying the same gain-importance caveat from Chapter 14.6. Held-out permutation importance (`permutation_importance` from `sklearn.inspection`) avoids that bias at the cost of one scoring pass per column per repeat, with zero refitting.

### All-relevant versus minimal-optimal

Before picking any selector, decide which question you are answering:

- **Minimal-optimal** finds the smallest set of columns that predicts well. If `chamber_7_pressure_mean` and `chamber_7_pressure_median` carry the same signal, a minimal-optimal selector drops one. This is what you want for a lean production model.
- **All-relevant** finds *every* column that carries real signal, including correlated siblings. When a process engineer or medical researcher asks "which sensors relate to excursions?", dropping half the correlated sensors hides part of the diagnosis.

Lasso and standard wrappers pursue minimal-optimal sets. Algorithms like **Boruta** pursue all-relevant sets: they duplicate your feature table, shuffle each copied column into pure noise ("shadow features"), fit a tree ensemble on real plus shadow columns, and keep every real column that consistently beats the strongest shadow feature.

### The mistake that produced the 0.91

The fab's $4.1 million mistake came down to two lines of code—fitting selection outside cross-validation instead of inside a `Pipeline`:

```python
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.feature_selection import SelectKBest, f_classif
from sklearn.model_selection import cross_val_score
from sklearn.pipeline import Pipeline

# Wrong: selection saw every row's label before cross-validation split the data.
X_sel = SelectKBest(f_classif, k=50).fit_transform(X, y)
leaky_scores = cross_val_score(
    GradientBoostingClassifier(), X_sel, y, cv=10, scoring="roc_auc"
)

# Right: selection runs inside each fold using only that fold's training rows.
# (No StandardScaler here: neither f_classif nor trees need scaling.)
pipe = Pipeline([
    ("select", SelectKBest(f_classif, k=50)),
    ("model", GradientBoostingClassifier()),
])
honest_scores = cross_val_score(pipe, X, y, cv=10, scoring="roc_auc")
```

This is the same rule from Chapter 10's imputer, Chapter 12's scaler, and Chapter 13's target encoder: **anything estimated from data is a fitted parameter and belongs inside the training split.** Choosing which 50 column names survive uses the data just as much as fitting a mean or a regression weight.

If you also tune *how many* features `k` to keep, picking the best `k` over a validation grid introduces a smaller upward bias of its own. The clean fix is something called "nested cross-validation", where an inner loop picks the setting (such as `k`) and an outer loop that never saw the choosing grades the result (in this case, a 5-fold grid search over `k` inside each of 5 outer folds):

```python
from sklearn.model_selection import GridSearchCV, cross_val_score

inner = GridSearchCV(
    pipe,
    {"select__k": [10, 25, 50, 100, 200]},
    scoring="roc_auc",
    cv=5,
)
honest = cross_val_score(inner, X, y, cv=5, scoring="roc_auc")
```

For each of the five candidate `k` values, nested CV runs 25 inner fits (5 inner folds × 5 outer folds, plus 5 outer refits = 130 total fits), compared to 5 CV fits per candidate (26 total fits) for naive grid search. Moving fixed `k=50` inside the fold explained the fab's giant drop from 0.91 to 0.66; nesting `k` removes the remaining tuning optimism.

---

## 15.3 Linear Dimensionality Reduction: PCA, ICA, LDA, PLS

Selection keeps original columns untouched. Sometimes, though, your table has hundreds or thousands of tightly correlated numeric columns—sensor traces, financial curves, image patches—and keeping only a handful throws away real combined signal. That is where **dimensionality reduction** comes in: instead of picking columns, you combine them into a smaller set of new columns.

Linear methods build each new column as a weighted sum—a straight-line recipe—of the original columns. Four linear tools show up repeatedly in practice, and each solves a distinct problem.

### PCA (Principal Component Analysis)

Start with a two-column table so you can see the whole mechanism in your head: 1,000 adults' `height` and `weight`. Plot height on the horizontal axis and weight on the vertical axis. The dots do not fill the whole square; they form a tilted diagonal cigar pointing from bottom-left (short and light) to top-right (tall and heavy). Most of the difference between any two people runs lengthwise along that cigar—roughly "overall body size." Only a narrow wiggle runs sideways across the cigar—roughly "build" (lean versus stocky for your height).

When you want to compress correlated numeric columns into fewer columns while losing as little spread as possible, the workhorse is something called "principal component analysis" (PCA), where you rotate your table's axes to line up with the directions your data actually spreads out along, keep the widest directions, and drop the thin ones (in our two-column example, replacing `height` and `weight` with one blended column like `0.71 * scaled_height + 0.71 * scaled_weight` for "overall size"). Each new axis is called a **principal component**, and every new component sits at a 90-degree angle to the ones before it so no two components repeat the same spread.

Now scale that picture from 2 columns to the fab's 4,000 sensor columns. Suppose those 4,000 columns really reflect 40 underlying physical knobs moving together. PCA mixes all 4,000 columns into 40 uncorrelated "recipe" columns ordered from largest spread to smallest spread, and discards the remaining 3,960 tiny-wiggle recipes. The share of the data's total spread captured by each component is its **explained variance ratio**, which gives you a fast read on your dataset's intrinsic dimension:

```python
from sklearn.decomposition import PCA
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

# Quick diagnostic on training data only: how many components cover 95% of spread?
X_scaled = StandardScaler().fit_transform(X_train)
cum_var = PCA().fit(X_scaled).explained_variance_ratio_.cumsum()

# Production usage: always fit scaler and PCA inside the pipeline
pipe = Pipeline([
    ("scale", StandardScaler()),
    ("pca", PCA(n_components=40, random_state=0)),
    ("model", LogisticRegression(max_iter=1000)),
])
```

Before dropping PCA into a pipeline, check how it interacts with your data and your model:

- **Scaling decides what PCA sees.** Variance is measured in squared units. If one column is revenue in dollars (ranging up to $10 million) and another is conversion rate (0 to 1), unscaled PCA puts almost 100 percent of its spread on revenue and hands you back the revenue column with extra steps. Standardizing first tells PCA to give every column an equal starting vote; skipping standardization says larger natural units should dominate. Make that choice deliberately.
- **PCA never looks at your target `y`.** PCA only asks "where does `X` spread out most?"—never "what separates good lots from bad lots?" Picture two parallel cigars of dots sitting close together, one red (fraud) and one blue (legitimate), both stretched wide horizontally. The widest spread runs horizontally along both cigars, so Component 1 completely mixes red and blue together! The thin sideways direction separating red from blue has tiny variance, so dropping low-variance components deletes the exact signal your classifier needed.
- **"Keep 95% of variance" is a compression heuristic, not an accuracy rule.** It works nicely for storage compression or checking how redundant a table is. For supervised ML, pick `n_components` using your downstream cross-validated metric (`GridSearchCV`), because the best predictive count often differs dramatically from the 95% variance point.
- **PCA is a fitted step.** Fitting PCA on the whole dataset before splitting leaks the distribution of your validation inputs into training. Always keep it inside `Pipeline`.
- **PCA often hurts tree ensembles and always erases walk-to attribution.** A decision tree asks single-column questions (`pressure > 4.2`). If your real threshold lives on one raw column, rotating all columns into dense 4,000-way blends smears that clean threshold across dozens of components, forcing the tree to spend depth reassembling what it used to read in one split. PCA pairs well with linear models, k-NN, and SVMs; test it skeptically with gradient boosting. And remember the fab: every component is a smoothie of all 4,000 inputs. You cannot un-blend a smoothie to tell a technician which chamber broke.
- **Row-count cap.** Mean-centered PCA produces at most `min(n - 1, p)` nonzero components.

Three PCA variants cover the common practical edge cases:

- **`TruncatedSVD(n_components=100, random_state=0)`** (from `sklearn.decomposition`) skips mean-centering so sparse matrices stay sparse instead of exploding RAM. Standard for text TF-IDF matrices (term frequency–inverse document frequency, a word-count table weighted so rare informative words count more than common filler words), where it is called latent semantic analysis.
- **`IncrementalPCA(n_components=40, batch_size=1024)`** fits in small minibatches when the full table will not fit in memory.
- **`KernelPCA(n_components=40, kernel="rbf")`** handles curved nonlinear structure via a kernel trick, at the cost of an `n × n` matrix that caps how many rows you can feed it.

(For large dense tables where you only ask for a small `n_components`, `PCA`'s default `svd_solver="auto"` automatically switches to a fast randomized approximation.)

### ICA (Independent Component Analysis)

PCA asks for directions that are uncorrelated and capture the most spread. Sometimes that is not your problem at all. Imagine two people speaking simultaneously in a room with two microphones placed in different corners. Each microphone records a blended mixture of Voice A and Voice B. Run PCA on the two recordings and it gives you "loudest combined direction" and "quieter perpendicular direction"—both still mixed voices.

When your columns are physical mixtures of separate sources and you want to un-mix them, you reach for something called "independent component analysis" (ICA), where you search for a linear un-mixing whose output signals are statistically independent of one another rather than merely uncorrelated (in the microphone example, recovering Voice A on channel 1 and Voice B on channel 2).

```python
from sklearn.decomposition import FastICA

sources = FastICA(n_components=2, random_state=0).fit_transform(X_mics)
```

In real ML prep, ICA shines on brainwave EEG recordings (separating blink artifacts from brain signal), audio, and overlapping sensor arrays. It is *not* a general-purpose table compressor: ICA outputs have no natural ordering (there is no "Component 1" by variance), arbitrary signs and scales, and it already runs PCA-style whitening underneath. If your goal is simply "fewer columns for a tabular classifier," use PCA or selection, not ICA.

### LDA (Linear Discriminant Analysis)

Remember why PCA failed on those two parallel red and blue cigars? It never looked at the color labels. When you want linear blends that explicitly separate known classes, you can use something called "linear discriminant analysis" (LDA), where you find the straight-line projections that push different classes' centers as far apart as possible while keeping each class tightly clustered around its own center (slicing cleanly sideways *between* the red cigar and the blue cigar instead of lengthwise through both).

```python
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis

pipe = Pipeline([
    ("scale", StandardScaler()),
    ("lda", LinearDiscriminantAnalysis(n_components=1)),
    ("model", LogisticRegression()),
])
```

Watch out for three hard constraints on LDA:

- **Strict component ceiling: at most `min(p, C - 1)` components for `C` classes.** With two classes (excursion vs healthy, fraud vs legitimate), `C - 1 = 1`: LDA can output *at most one column*. With ten product categories, at most nine columns. That is sometimes a wonderfully clean single score, and sometimes a dealbreaker if your downstream model needs more capacity.
- **Bell-curve and equal-spread assumptions.** LDA works best when each class forms a roughly bell-shaped cloud with similar spread. When classes have very different shapes, `QuadraticDiscriminantAnalysis` relaxes the equal-spread assumption at the cost of estimating a separate covariance matrix per class (requiring more rows per class).
- **Acronym trap.** In NLP, "LDA" also stands for *latent Dirichlet allocation*, a topic-modeling algorithm with zero connection to linear discriminant analysis.

### PLS (Partial Least Squares)

What if you want supervised linear blends—like LDA, peeking at your target `y`—but you are predicting a continuous number (like house price or yield percentage), or you have binary classification and want 10 components instead of LDA's 1-component ceiling?

That gap is filled by something called "partial least squares" (PLS), where you build weighted mixtures of `X` chosen specifically to move together with `y` rather than merely explaining variance inside `X`.

```python
from sklearn.cross_decomposition import PLSRegression

pls = PLSRegression(n_components=10)
X_pls = pls.fit_transform(X_train, y_train)[0]
```

PLS handles `p > n` comfortably (like 4,000 sensors on 1,200 rows) and is a staple in spectroscopy and chemical process analytics for exactly the kind of table the fab had. It works directly for regression and is frequently used with 0/1 binary targets (often called PLS-DA) as a supervised preprocessor. Always fit it inside cross-validation, because peeking at `y` means outside-the-fold fitting leaks labels just like target encoding.

---

## 15.4 Non-Linear Methods: t-SNE, UMAP, Autoencoders

Linear methods only rotate, stretch, and project your data along straight lines. Sometimes the real structure in your data is curved or wrapped so tightly that no straight-line shadow can separate it.

Picture a scatter plot shaped like a target bullseye: red dots clustered in the center, surrounded completely by a donut ring of blue dots. Try drawing any straight line across that page and projecting every dot onto that line (the way PCA or LDA works): the blue dots from the left and right sides of the ring smash right on top of the red bullseye. Or picture a flat sheet of paper with two colored stripes rolled up tightly into a Swiss roll—in 3D space, points from different layers sit right next to each other, even though walking along the paper they are far apart. Separating shapes like these requires bending or unrolling the space, which is what **nonlinear dimensionality reduction** does.

The three nonlinear tools you will meet most often—t-SNE, UMAP, and autoencoders—split sharply between **visualization** and **production ML features**. Mixing those two jobs up is one of the most common mistakes in applied ML.

### t-SNE: Seeing High-Dimensional Clusters on a 2D Screen

Suppose you have 4,000 sensor columns (or 768 numbers from a text embedding) and you want to *look* at your dataset with your own eyes. Are excursion lots clumping into two distinct failure modes? Did two sensor vendors accidentally split your data into two separate islands? You cannot plot 4,000 axes on a laptop monitor; you need two axes—an `(x, y)` scatter plot.

A widely used tool for drawing that 2D map is something called "t-SNE" (short for t-distributed stochastic neighbor embedding), where you check which rows sit closest to each other in high-dimensional space and shove points around on a 2D page until close neighbors stay close together (turning 4,000 columns per wafer lot into two chart coordinates you can color by excursion status).

```python
from sklearn.manifold import TSNE

# For plotting and exploration; scikit-learn initializes from PCA by default
coords_2d = TSNE(n_components=2, perplexity=30, random_state=0).fit_transform(X_scaled)
```

Because t-SNE produces crisp, dramatic islands on a scatter plot, teams are constantly tempted to save those two coordinates as new feature columns and feed them into a classifier. **Treat a t-SNE embedding as a chart, not as an ML feature column.**

First, scikit-learn's `TSNE` has no `.transform()` method. It optimizes positions solely for the specific batch of rows you hand it; there is no learned formula to place tomorrow's new wafer lot onto the same map without refitting the whole dataset.

Second, even as a chart, three visual details in a t-SNE plot look like real measurements and are actually artifacts of the layout algorithm:

- **Gaps between islands mean almost nothing.** Two clusters pushed far apart on the page are not necessarily more different than two clusters sitting side by side. t-SNE focuses on keeping immediate neighbors together and pays little attention to long-range distances.
- **Cluster area means almost nothing.** t-SNE expands sparse regions and compresses dense ones, so a wide blob does not mean higher variance or more spread than a tight blob.
- **Perplexity reshapes the picture.** The `perplexity` dial controls roughly how many neighbors each point tries to stay near. Running the exact same table at `perplexity=5`, `30`, and `100` can split one cluster into three or merge separate ones. Never report a visual pattern from a single t-SNE plot without checking that it survives multiple perplexities and random seeds.

### UMAP: Faster Maps, Tempting Pipeline Trap

A newer neighbor-mapping algorithm is something called "UMAP" (short for Uniform Manifold Approximation and Projection, installed from the third-party `umap-learn` library), where you build a local neighbor graph across your rows and lay that graph out in 2D or a handful of dimensions so connected neighborhoods stay intact.

```python
import umap  # from umap-learn

reducer = umap.UMAP(n_components=2, n_neighbors=15, min_dist=0.1, random_state=0)
coords_2d = reducer.fit_transform(X_scaled)
```

UMAP runs much faster than t-SNE on large tables and, unlike scikit-learn's `TSNE`, exposes a `.transform()` method—which is why engineers regularly drop it into ML pipelines as a nonlinear replacement for PCA. (Its reputation for preserving global layout far better than t-SNE is partly an initialization effect: once t-SNE starts from PCA, as scikit-learn now does by default, much of that gap narrows.)

Before putting UMAP into a production feature pipeline, weigh what you are signing up for:

- **Stochastic and sensitive.** Changing `random_state`, `n_neighbors`, or `min_dist` shifts the entire coordinate system.
- **Uninterpretable and non-monotone.** Like PCA—only worse, because there is not even a linear weight table to inspect—a UMAP coordinate cannot tell an engineer or regulator why a row scored high, and small input shifts can move a projected point unpredictably.
- **Supervised UMAP leaks hard.** Passing `y` into `reducer.fit(X, y)` turns UMAP into a target-derived transform with every leakage hazard from Chapter 13's target encoding. Fit it on the whole table before cross-validation and you can manufacture a fictional 0.99 AUC out of thin air. If you ever test supervised UMAP, keep it strictly inside each training fold.

For 95 percent of tabular ML projects, use t-SNE and UMAP as exploratory scatter plots—to spot clusters, bad labels, or vendor splits—and leave them out of your serving pipeline.

### Autoencoders: Neural Compression Through a Bottleneck

If you genuinely have curved, nonlinear patterns *and* enough rows to learn them, the neural-network approach is something called an "autoencoder", where you train a neural network to squeeze every input row down through a narrow middle layer (the bottleneck) and then reconstruct the original row back out on the far side (turning 4,000 inputs into 32 compressed numbers and trying to rebuild all 4,000 from those 32). If the network can rebuild the inputs accurately from only 32 numbers, those 32 middle-layer values must have captured the real structure of the data.

```python
import torch.nn as nn

# Minimal PyTorch bottleneck architecture: 4000 inputs -> 32 compressed -> 4000 reconstructed
autoencoder = nn.Sequential(
    nn.Linear(4000, 256), nn.ReLU(),
    nn.Linear(256, 32),   nn.ReLU(),   # bottleneck representation
    nn.Linear(32, 256),   nn.ReLU(),
    nn.Linear(256, 4000),
)
```

Three practical realities decide whether an autoencoder is worth the effort:

- **Without nonlinearity, you just rebuilt PCA the hard way.** A linear autoencoder trained with squared error lands on the exact same subspace as PCA, except slower, non-deterministic, and without ordered orthogonal axes. Only reach for an autoencoder when you have genuine nonlinear structure and the rows to learn it.
- **Neural networks are data-hungry.** On 1,200 rows—the fab's table—an autoencoder with thousands of weights will memorize your training set rather than compress it. Autoencoders earn their keep on large, dense datasets (tens or hundreds of thousands of rows, sensor arrays, audio, images).
- **Reconstruction error doubles as an anomaly feature.** A row the trained autoencoder struggles to reconstruct looks unlike normal training history. That per-row reconstruction error is a direct anomaly score, tying straight back to Chapter 11's outlier detectors. (Two common variants you will hear named: *denoising autoencoders* add noise to inputs during training so the bottleneck learns steadier features, and *variational autoencoders* shape the bottleneck into a smooth probability distribution so you can also generate synthetic examples.)

For images and text specifically, teams rarely train custom autoencoders from scratch anymore; pretrained foundation models already provide far richer embeddings, which Chapters 16 and 17 cover directly.

---

## 15.5 Feature Selection for Different ML Algorithms

Feature selection depends heavily on which algorithm sits downstream. Different model families break under different kinds of bad columns:

**k-Nearest Neighbors and distance-based models suffer most from irrelevant noise.** Every junk column adds its random differences straight into every Euclidean distance calculation with no way to down-weight it. Aggressive feature selection (or careful scaling plus reduction) helps k-NN and RBF-kernel SVMs more than almost any other family.

**Linear and logistic regression suffer most from redundant columns.** Feed a regression model `square_feet` and `square_meters` together and the math cannot tell whether to put weight `+100` on `square_feet` and `0` on `square_meters`, or `+500` on one and `-400` on the other. Predictions may still look fine (especially with ridge/L2 regularization), while individual coefficients swing wildly and even flip sign. The standard diagnostic is something called the "variance inflation factor" (VIF), where you regress each feature against all the other features and measure how completely the rest of the table can predict it (from `statsmodels.stats.outliers_influence import variance_inflation_factor`; a VIF of 5 means 80% of that column's variance is already explained by other columns, and 10 means 90%). If you only want predictions, ridge handles redundancy calmly; if stakeholders or regulators read the coefficients, prune redundant columns first.

**Tree ensembles tolerate noise better, but still pay two taxes.** A single tree can ignore a useless column, yet random forests and gradient-boosted trees with column subsampling (`max_features` or `colsample_bytree < 1`) hand each split a random slice of columns. If 95 percent of your table is junk, most candidate splits contain mostly junk, diluting tree quality. Redundant columns also split feature-importance credit across siblings—three correlated columns each look modestly important even when the underlying concept drives the whole model.

**Naive Bayes breaks its probability calibration on redundant columns.** Because Naive Bayes assumes every input column is independent given the class, it multiplies evidence across columns. Pass a customer's salary three times (`salary_usd`, `salary_eur`, `monthly_pay`) and Naive Bayes counts that single fact three times, shoving predicted probabilities toward extreme 0.001 and 0.999 values. Ranking (AUC) may survive while probability calibration collapses. Always deduplicate correlated columns before Naive Bayes.

**Regularized linear models on wide sparse inputs often need no selection at all.** Millions of sparse text n-grams with L2 regularization work reliably because each column is mostly zero and carries tiny individual weight. That is the honest exception to aggressive pruning.

**Neural networks learn internal combinations on their own**, so manual pruning matters less for accuracy than in k-NN or linear models, though wider inputs still inflate first-layer parameter counts and serving costs.

Match your selector to the downstream model's inductive bias (the kinds of patterns that model is built to capture—straight-line weights for lasso, axis-aligned thresholds for trees), and always validate the final column set using the actual model you intend to ship. Selecting columns with lasso and handing them to gradient boosting filters your table through a linear lens first—often a reasonable shortcut, as long as you verify it did not drop nonlinear interactions your trees wanted.

---

## 15.6 Stability and Interpretability Considerations

### Check whether your feature list survives resampling

Remember the lasso's coin-flip behavior on correlated columns: rerun your selection on a slightly different sample of rows and a different sibling wins. Teams regularly discover that last quarter's top 30 features and this quarter's top 30 features only overlap by 18 columns, even though nothing changed in the business.

To see which columns are genuinely solid versus lucky coin-flip winners, use something called "stability selection", where you rerun your selector across many random subsamples of the training data and track how often each column survives (for instance, 50 half-samples with a survival percentage printed beside every column name):

```python
from collections import Counter
from sklearn.model_selection import StratifiedShuffleSplit

counts = Counter()
splitter = StratifiedShuffleSplit(n_splits=50, train_size=0.5, random_state=0)
for train_idx, _ in splitter.split(X, y):
    l1_pipe.fit(X.iloc[train_idx], y.iloc[train_idx])
    kept = l1_pipe.named_steps["model"].coef_[0] != 0
    counts.update(X.columns[kept])

for name, hits in counts.most_common(40):
    print(f"{hits / 50:.0%}  {name}")
```

A column surviving 96 percent of resamples behaves very differently from one surviving 38 percent of the time, yet a plain list of selected names hides that gap completely. Equally important: if a column misses the cut, that does not prove it is irrelevant—it may simply be the sibling that lost the coin flip. Avoid reporting a minimal-optimal list as "these 30 factors matter and everything else does not."

### Select by correlated clusters instead of individual columns

Rather than letting a selector fight arbitrarily over near-duplicate columns, group correlated columns into clusters first, decide which clusters matter, and pick one representative per cluster on clear engineering grounds—cheapest to compute, cleanest upstream lineage, easiest for operators to inspect.

```python
import numpy as np
from scipy.cluster.hierarchy import fcluster, linkage
from scipy.spatial.distance import squareform

corr = X.corr(method="spearman").fillna(0.0).to_numpy()
dist = np.clip(1.0 - np.abs(corr), 0.0, 1.0)
np.fill_diagonal(dist, 0.0)
Z = linkage(squareform(dist, checks=False), method="average")
cluster_id = fcluster(Z, t=0.3, criterion="distance")
```

Clustering also fixes broken permutation importance. Scrambling `square_feet` alone while `square_meters` sits untouched lets the model read the exact same house size from the sibling, making both look unimportant. Scrambling an entire cluster together reveals the group's true contribution. Teams routinely discover that 400 columns collapse into 60 or 70 clusters, turning an overwhelming selection search into a manageable set of decisions.

### Interpretability is an operational requirement

The fab walked away from a 0.71 PCA model in favor of a 0.74 nine-column model—and would likely have chosen the nine columns even at 0.69—because of what happens *after* a prediction fires.

Before choosing reduction over selection, check who consumes the output:

- **Queue ranking** rarely requires per-column attribution. Nobody asks why batch 4,418 ranked third in an automated triage queue.
- **Human investigation** almost always requires attribution. If an alert sends a technician to a machine, a nurse to a patient, or a fraud analyst to an account, they need named inputs they can verify.
- **Regulated decisions** legally require attribution. Under US consumer lending rules (ECOA / Regulation B), adverse-action notices must state—or disclose the applicant's right to request—specific principal reasons for a credit denial. "Principal Component 14 was low" fails that bar, ruling out opaque reduction in favor of interpretable selection.

Monitoring favors selection too. Nine named columns are nine charts an on-call engineer can alert on and trace back to an upstream sensor or table. Forty blended components only tell you that *something* shifted somewhere across 4,000 inputs.

### Three practical habits

**Test against a random and shadow baseline.** Compare your selected 50 columns against 50 random columns, and against a shuffled shadow-feature benchmark (duplicate `X`, shuffle each copy independently, concatenate, fit, and check how many real columns fall below the best shuffled column). If random columns match your selector's score, your selector is adding complexity without signal.

**Reselect on a calm cadence.** Feature usefulness drifts as tools wear, recipes change, and customer behavior shifts. Re-running selection quarterly or semiannually catches stale columns; churning your feature list every week creates nonstop revalidation and governance overhead.

**Log what you dropped and why.** One line per removed column—"redundant with `chamber_7_pressure_std`, Spearman 0.94" or "survived 22% of stability resamples"—prevents the next engineer from rebuilding the same dead column six months later and stops the silent feature bloat Chapter 14 warned about.

---

## Quick Wins: Four Things You Can Do This Week

**Grep for selection outside a pipeline (10 min).** Search your training code for `SelectKBest`, `SelectFromModel`, `RFE`, `PCA`, `fit_transform`, and hand-rolled "keep top N by correlation" filters. Every one that runs before `train_test_split` or outside `Pipeline` is inflating your offline metrics.

**Count your correlation clusters (20 min).** Run the hierarchical clustering snippet from Section 15.6 on your current training matrix at `t=0.3` and compare cluster count against column count. That ratio shows immediately how much of your feature set is pure duplication.

**Add a shadow-feature floor (15 min).** Concatenate a column-shuffled copy of your training features onto `X`, refit your tree model, and inspect importances. Any real column scoring below the strongest shuffled shadow column is an immediate candidate for deletion.

**Print survival frequencies instead of a single list (30 min).** Wrap your current selector in the 50-subsample stability loop from Section 15.6. Expect to find that a noticeable chunk of your "core" features drop out in more than half the resamples.

---

## Your Homework

### Exercise 1: Measure Your Own Illusion (Time: ~1 hour)

Take a real model and dataset from your work. Compute two cross-validated scores: first, select your top features once across the entire dataset and then cross-validate; second, put the identical selector inside a `Pipeline` and cross-validate so each fold selects solely from its training rows. Record both numbers and the gap. If the gap is tiny, your feature-to-row ratio is healthy; if it jumps several points, you just caught a fab-sized illusion before it reached production.

### Exercise 2: Make PCA Argue For Itself (Time: ~1 hour)

Compare three pipelines on the same dataset using nested cross-validation: your current raw features, PCA keeping 95 percent of explained variance, and PCA with `n_components` tuned on the downstream score. Run all three with a linear model and again with gradient boosting. Check whether the 95-percent variance rule agrees with the best predictive component count, and whether PCA helps the linear model while hurting the trees.

### Exercise 3: The Walk-To Test (Time: ~45 minutes)

Pull the ten highest-scoring predictions from your current model and write one plain sentence per row telling the operator what to check and why. Repeat the exercise using whatever compressed representation you are considering (PCA components, UMAP coordinates, autoencoder latents). If you cannot write a concrete sentence telling an operator where to look, your problem needs selection rather than reduction.

---

## Bridge to Chapter 16

That wraps up Part V and the stretch of chapters where your data already sits cleanly in rows and columns. From Chapter 10 through Chapter 15—missing data, outliers, scaling, categorical encoding, feature creation, and feature selection—every step assumed a table was waiting for you.

Part VI moves to data that does not start as a table at all. An image is hundreds of thousands of integers whose meaning shifts with color space, orientation tags, and file compression. Video is a stream of interdependent compressed frames where seeking one frame decodes thirty. Text and audio have their own structural traps before a single number reaches a model.

The intrinsic-dimension lesson carries straight across. A `224 × 224` RGB image holds 150,528 raw numbers whose true structure lives in far fewer dimensions—most of modern computer vision is about extracting that lower-dimensional representation cleanly. What changes in Part VI is timing: turning raw files into honest numerical representations happens at the very front of the pipeline, and getting it wrong corrupts every step downstream.

Chapter 16 starts with images and video, where the file sitting on disk is routinely not the thing its filename promises.

---

*P.S. — Somebody should have walked onto the factory floor and looked at the wall. That hand-updated control chart taped to a pillar near the etch bay had been solving part of the yield problem for years before a single sensor trace landed in the warehouse. The team that built the 4,000-column model never saw it because it wasn't in the database. Walk the floor: the strongest feature in the building is often already taped to a wall by somebody who assumed everyone knew.*
