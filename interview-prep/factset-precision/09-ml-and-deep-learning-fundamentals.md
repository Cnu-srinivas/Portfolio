# 09 — ML and Deep Learning Fundamentals

**Role:** Python AI/ML Engineer – GenAI & LLM Systems (Precision Technologies → end client FactSet)
**Purpose of this file:** the "ML" in "AI/ML Engineer". These are the warm-up and sanity-check questions an interviewer uses to make sure someone who builds LLM and RAG systems also understands the ground floor: what overfitting is, why a fraud model with 99% accuracy can be useless, why you can't shuffle stock data before splitting it, and what a training loop actually does.

> **How each topic is laid out**
> 1. **Definition**: a crisp 1–3 sentence version you can say word for word.
> 2. **Drill-down**: the parts, each key term defined, how it works step by step, variants, a comparison table, when to use / not use, pros and limits.
> 3. **Theoretical example**: worked by hand with small numbers or an ASCII diagram, plus an everyday analogy. This is where the *why* lives.
> 4. **Code**: only where it clarifies, kept short, after the theory.
> 5. **Common traps / misconceptions.**
> 6. **Q&A** at the end of each section: Basic / Intermediate / Advanced (and a mixed Scenario section in §9). Answers are written the way you should *say* them: direct first sentence, then why, then a short example.

> **Ground rules while answering**
> - Your day job is mostly LLM/RAG/agents, so classical ML may be rusty. Interviewers want **clear reasoning**, not recitation. Get the intuition right and name the trap, and you pass.
> - Use financial examples: whether a company beats earnings estimates, credit default, card fraud, news sentiment, anomalies in price feeds.
> - Never quote a number about your own work that you can't defend. Where this file says `[your example]`, put in something real from your own projects.
> - Thresholds and rules of thumb here are **conventions, not laws**. Say "a common rule of thumb is…" out loud.
> - Bridge to your strengths: leakage, imbalance, calibration, drift and offline-vs-online evaluation all apply to LLM systems too. Say so when it fits.

---

## Table of Contents

0. [Glossary](#0-glossary)
1. [ML basics](#1-ml-basics)
   - 1.1 Kinds of learning · 1.2 Regression vs classification · 1.3 Train/val/test and cross-validation · 1.4 Bias–variance, over/underfitting · 1.5 Regularization · 1.6 Data leakage · 1.7 Class imbalance · 1.8 Feature engineering, scaling, encoding, missing values
2. [Algorithms, simply explained](#2-algorithms-simply-explained)
   - 2.1 Linear regression · 2.2 Logistic regression · 2.3 Decision trees · 2.4 Random forest · 2.5 Gradient boosting · 2.6 SVM · 2.7 k-NN · 2.8 Naive Bayes · 2.9 k-means · 2.10 DBSCAN · 2.11 PCA · 2.12 Isolation forest · 2.13 When to use which
3. [Metrics and choosing them from business cost](#3-metrics-and-choosing-them-from-business-cost)
   - 3.1 Confusion matrix, accuracy, precision, recall, F1 · 3.2 ROC-AUC vs PR-AUC · 3.3 Log loss and calibration · 3.4 Regression metrics · 3.5 Ranking metrics · 3.6 Choosing the metric from business cost
4. [Optimization and deep learning](#4-optimization-and-deep-learning)
   - 4.1 Loss functions · 4.2 Gradient descent and learning rate · 4.3 Optimizers (momentum, Adam, AdamW) · 4.4 Neural networks and backpropagation · 4.5 Activation functions · 4.6 Vanishing/exploding gradients · 4.7 BatchNorm vs LayerNorm · 4.8 CNN, RNN, LSTM · 4.9 Attention → transformers · 4.10 Embeddings · 4.11 Transfer learning · 4.12 A minimal PyTorch training loop
5. [NLP before and alongside LLMs](#5-nlp-before-and-alongside-llms)
   - 5.1 Bag-of-words and TF-IDF · 5.2 word2vec and static embeddings · 5.3 BERT vs GPT · 5.4 Small fine-tuned models vs LLM zero-shot · 5.5 NER for tickers and companies
6. [Time series in finance](#6-time-series-in-finance)
   - 6.1 Stationarity and returns · 6.2 Autocorrelation, lags and rolling features · 6.3 Walk-forward validation, purging, embargo · 6.4 Why random splits are wrong · 6.5 Model families
7. [MLOps](#7-mlops)
   - 7.1 Lifecycle · 7.2 Experiment tracking and reproducibility · 7.3 Model registry · 7.4 Feature stores · 7.5 Serving patterns · 7.6 Drift and monitoring (PSI, KS) · 7.7 Retraining triggers · 7.8 A/B testing, shadow, canary · 7.9 SageMaker Pipelines
8. [Statistics essentials](#8-statistics-essentials)
   - 8.1 Distributions · 8.2 CLT · 8.3 Hypothesis tests and p-values · 8.4 Confidence intervals · 8.5 Multiple testing · 8.6 Correlation vs causation · 8.7 A/B test sample size
9. [Scenario questions (mixed)](#9-scenario-questions-mixed)
10. [Cheat sheet](#10-cheat-sheet)
11. [Top 20 most likely questions](#11-top-20-most-likely-questions)

Q&A numbering runs continuously through the file (Q1 → Q145).

---

## 0. Glossary

One line each. If an interviewer says a term you blank on, this is the 5-second version.

### Core ML
| Term | One-line definition |
|---|---|
| Feature | An input variable the model uses (e.g. debt-to-income ratio). |
| Label / target | The value the model is trained to predict (e.g. defaulted yes/no). |
| Supervised learning | Learning a mapping from inputs to known labels. |
| Unsupervised learning | Finding structure (clusters, components, outliers) in data without labels. |
| Self-supervised learning | Creating labels from the data itself (masked/next word) to pretrain a model. |
| Semi-supervised learning | Using a few labels plus many unlabeled examples. |
| Weak supervision | Training on noisy labels produced by rules, heuristics or an LLM. |
| Reinforcement learning | An agent learns actions that maximise cumulative reward from an environment. |
| Regression | Predicting a continuous number. |
| Classification | Predicting a category, usually via a probability plus a threshold. |
| Decision threshold | The probability cut-off that turns a score into a yes/no decision. |
| Training set | Data the model's parameters are fit on. |
| Validation set | Data used to choose hyperparameters, features, thresholds and models. |
| Test set | Data used once at the end for an unbiased performance estimate. |
| Hyperparameter | A setting chosen before training (tree depth, learning rate), not learned from data. |
| Parameter | A value learned during training (weights, split thresholds). |
| Cross-validation (CV) | Rotating which part of the data is held out, then averaging the scores. |
| Stratified k-fold | k-fold that keeps class proportions equal in every fold. |
| GroupKFold | k-fold that keeps all rows of one group (company, customer) in the same fold. |
| TimeSeriesSplit | CV where each fold trains on the past and validates on the following period. |
| Walk-forward validation | Repeatedly train on data up to time t, test on t → t+h, then roll forward. |
| Bias (statistical) | Error from a model being too simple to capture the true pattern. |
| Variance (model) | Error from a model being too sensitive to the specific training sample. |
| Irreducible error | Noise in the target that no model can remove. |
| Overfitting | Fitting noise: good on training data, poor on new data. |
| Underfitting | Too simple: poor on both training and new data. |
| Learning curve | Plot of train/validation score vs training-set size (or epochs). |
| Regularization | Any technique that penalises complexity to reduce overfitting. |
| L1 (Lasso) | Penalty on the sum of absolute weights; drives some weights exactly to zero. |
| L2 (Ridge / weight decay) | Penalty on the sum of squared weights; shrinks all weights smoothly. |
| Elastic Net | A weighted mix of L1 and L2 penalties. |
| Dropout | Randomly zeroing activations during training so the network can't rely on any one unit. |
| Early stopping | Stopping training when validation performance stops improving. |
| Data leakage | Training uses information that won't exist at prediction time. |
| Look-ahead bias | Leakage from using data timestamped after the decision moment. |
| Target leakage | A feature that is caused by, or contains, the label. |
| Survivorship bias | Using only entities that still exist today, hiding failures. |
| Point-in-time data | Data exactly as it was known on each historical date (no restatements). |
| Class imbalance | One class is much rarer than the other(s). |
| Undersampling / oversampling | Removing majority rows / duplicating minority rows in training. |
| SMOTE | Creates synthetic minority samples by interpolating between minority neighbours. |
| Class weights | Making errors on the rare class cost more in the loss. |
| Feature engineering | Turning raw data into informative model inputs. |
| Standardization | Rescaling to mean 0, standard deviation 1. |
| Normalization (min-max) | Rescaling to a fixed range, usually [0, 1]. |
| One-hot encoding | One binary column per category. |
| Ordinal encoding | Integer codes for ordered categories. |
| Target encoding | Replacing a category with a (smoothed, out-of-fold) mean of the target. |
| Imputation | Filling in missing values. |
| Pipeline (sklearn) | A chain of preprocessing + model steps fit together, preventing CV leakage. |

### Algorithms
| Term | One-line definition |
|---|---|
| Linear regression | Predicts a number as a weighted sum of features, fit by least squares. |
| Ordinary least squares (OLS) | Choosing weights that minimise the sum of squared errors. |
| Multicollinearity | Features highly correlated with each other, making coefficients unstable. |
| Logistic regression | A linear model on log-odds, passed through a sigmoid to give a probability. |
| Sigmoid | σ(z) = 1/(1+e^(−z)); squashes any number into (0, 1). |
| Log-odds (logit) | ln(p/(1−p)). |
| Odds ratio | e^coefficient: how much the odds multiply per unit increase of a feature. |
| Decision tree | A learned flowchart of feature-threshold questions. |
| Gini impurity | 1 − Σ pₖ²; chance two random items in a node have different classes. |
| Entropy | −Σ pₖ log₂ pₖ; uncertainty of the class mix in a node. |
| Information gain | Reduction in impurity achieved by a split. |
| Bagging | Training models on bootstrap samples and averaging them. |
| Bootstrap sample | A sample of n rows drawn with replacement from n rows. |
| Random forest | Bagged decision trees with random feature subsets at each split. |
| Out-of-bag (OOB) score | Validation score using, for each row, only trees that didn't train on it. |
| Boosting | Training models sequentially, each correcting the errors of the ensemble so far. |
| Gradient boosting | Boosting where each new tree fits the negative gradient of the loss. |
| Learning rate (shrinkage) | The fraction of each new tree's prediction added to the ensemble. |
| XGBoost / LightGBM / CatBoost | Popular gradient-boosting libraries (robust / fast / categorical-friendly). |
| Monotonic constraint | Forces the prediction to only rise (or only fall) as a feature increases. |
| SHAP values | Additive per-feature contributions to one prediction, based on Shapley values. |
| Permutation importance | Drop in validation score when one feature's values are shuffled. |
| SVM | Finds the class boundary with the widest margin. |
| Margin | The distance between the decision boundary and the nearest points. |
| Support vectors | The training points that sit on or inside the margin and define the boundary. |
| Kernel trick | Computing similarities as if in a higher-dimensional space without building it. |
| Hinge loss | max(0, 1 − y·score); the SVM loss. |
| k-NN | Predicts from the k most similar training examples. |
| Curse of dimensionality | In many dimensions, data becomes sparse and distances become less informative. |
| Naive Bayes | Bayes' rule with the assumption that features are independent given the class. |
| Laplace smoothing | Adding a small count to every word so unseen words don't zero out a probability. |
| k-means | Clusters points by repeatedly assigning to the nearest centre and recomputing centres. |
| Inertia | Sum of squared distances from points to their cluster centres. |
| Silhouette score | How much closer a point is to its own cluster than to the next nearest (−1 to 1). |
| DBSCAN | Density-based clustering that grows clusters from dense core points and labels the rest noise. |
| Core / border / noise point | Dense point / near a core point but not dense itself / neither. |
| PCA | Rotates data onto orthogonal axes ordered by variance explained. |
| Principal component | A direction of maximum remaining variance (an eigenvector of the covariance matrix). |
| Explained variance ratio | Share of total variance captured by a component. |
| Isolation forest | Anomaly detector: anomalies get isolated by random splits in fewer steps. |
| Contamination | Expected fraction of anomalies; sets isolation forest's threshold. |

### Metrics
| Term | One-line definition |
|---|---|
| Confusion matrix | 2×2 table of TP, FP, FN, TN counts. |
| True positive (TP) | Predicted positive, actually positive. |
| False positive (FP) | Predicted positive, actually negative (Type I error, false alarm). |
| False negative (FN) | Predicted negative, actually positive (Type II error, miss). |
| True negative (TN) | Predicted negative, actually negative. |
| Accuracy | (TP+TN) / all. |
| Precision | TP / (TP+FP): of what I flagged, how much was right. |
| Recall (sensitivity, TPR) | TP / (TP+FN): of what was there, how much I caught. |
| Specificity (TNR) | TN / (TN+FP). |
| False positive rate (FPR) | FP / (FP+TN) = 1 − specificity. |
| F1 score | Harmonic mean of precision and recall. |
| Fβ score | F-score weighting recall β times as much as precision. |
| ROC curve | TPR vs FPR across all thresholds. |
| ROC-AUC | Probability a random positive is scored above a random negative. |
| PR curve | Precision vs recall across all thresholds. |
| PR-AUC / average precision | Area under the PR curve; baseline equals the positive rate. |
| Log loss (cross-entropy) | Average −log of the probability assigned to the true class. |
| Brier score | Mean squared error between predicted probability and the 0/1 outcome. |
| Calibration | Predicted probabilities match observed frequencies (0.2 means 20% happen). |
| Reliability diagram | Plot of predicted probability bins vs observed frequency. |
| Platt scaling | Calibrates scores by fitting a logistic regression on them. |
| Isotonic regression | Calibrates scores with a flexible monotonic step function. |
| MAE | Mean absolute error. |
| MSE / RMSE | Mean squared error / its square root (in target units). |
| R² | 1 − SSE/SST: share of target variance explained versus predicting the mean. |
| MAPE | Mean absolute percentage error; explodes when actuals are near zero. |
| WAPE / sMAPE / MASE | Safer alternatives to MAPE (weighted, symmetric, scaled by a naive forecast). |
| Precision@k / Recall@k | Share of the top k that are relevant / share of relevant items found in the top k. |
| MRR | Mean of 1/rank of the first relevant result. |
| NDCG | Ranking quality that rewards relevant items near the top, normalised to [0, 1]. |

### Deep learning
| Term | One-line definition |
|---|---|
| Loss function | The number training minimises, measuring how wrong predictions are. |
| Gradient | Vector of partial derivatives: how the loss changes with each parameter. |
| Gradient descent | Repeatedly step parameters in the direction that lowers the loss. |
| Batch / mini-batch / SGD | Gradient from all data / a small batch / one example per step. |
| Epoch | One full pass over the training data. |
| Learning rate | Step size of each parameter update. |
| LR schedule / warmup | Changing the learning rate over training / starting small and ramping up. |
| Momentum | Accumulating past gradients to smooth and speed up descent. |
| Adam | Optimizer using per-parameter running means of gradients and squared gradients. |
| AdamW | Adam with weight decay applied directly to weights (decoupled), not via the gradient. |
| Backpropagation | Computing all gradients efficiently with the chain rule from output back to input. |
| Activation function | Non-linearity applied after a layer (ReLU, GELU, sigmoid, tanh). |
| Softmax | Turns a vector of scores into probabilities that sum to 1. |
| Vanishing gradient | Gradients shrink layer by layer so early layers barely learn. |
| Exploding gradient | Gradients grow layer by layer and destabilise training. |
| Gradient clipping | Capping gradient size to stop explosions. |
| Residual (skip) connection | Adding a layer's input to its output so gradients have a direct path. |
| Batch normalization | Normalises each feature across the batch. |
| Layer normalization | Normalises across features within each single example. |
| RMSNorm | LayerNorm without mean-centering; used in most modern LLMs. |
| CNN | Network that slides shared filters over inputs to detect local patterns. |
| RNN | Network that processes a sequence step by step with a hidden state. |
| LSTM / GRU | RNNs with gates that control what to remember and forget. |
| Attention | A weighted average of values, with weights from query–key similarity. |
| Self-attention | Attention where every token attends to all tokens in the same sequence. |
| Transformer | Architecture built from self-attention and feed-forward layers, no recurrence. |
| Embedding | A learned dense vector representing a discrete item (word, ticker, user). |
| Cosine similarity | Similarity of two vectors by the angle between them. |
| Transfer learning | Reusing a model pretrained on a large task for a new, smaller task. |
| Fine-tuning | Continuing training of a pretrained model on task-specific data. |
| Feature extraction (frozen) | Using a pretrained model's outputs as features without updating it. |
| PEFT / LoRA | Fine-tuning only a small set of added parameters (e.g. low-rank adapters). |

### NLP
| Term | One-line definition |
|---|---|
| Tokenization | Splitting text into units (words or sub-words) mapped to IDs. |
| Bag-of-words | Representing text as word counts, ignoring order. |
| TF-IDF | Word weight = frequency in the document × rarity across documents. |
| n-gram | A sequence of n consecutive tokens ("beats estimates" is a bigram). |
| word2vec | Learns static word vectors by predicting context words (skip-gram) or the centre word (CBOW). |
| Static vs contextual embedding | One vector per word everywhere vs a vector that depends on surrounding text. |
| BERT | Encoder-only transformer pretrained with masked language modelling; reads both directions. |
| GPT | Decoder-only transformer pretrained to predict the next token; reads left to right. |
| Masked language modelling (MLM) | Pretraining by predicting hidden tokens. |
| Causal language modelling | Pretraining by predicting the next token. |
| FinBERT | BERT adapted to financial text, commonly used for sentiment. |
| Zero-shot / few-shot | Doing a task from instructions only / with a few examples in the prompt. |
| Distillation | Training a small model to imitate a larger model's outputs. |
| NER | Named entity recognition: finding spans like companies, people, tickers. |
| BIO tagging | Labelling each token Begin / Inside / Outside of an entity. |
| Entity linking | Mapping a mention ("Apple") to a unique ID in a reference database. |

### Time series
| Term | One-line definition |
|---|---|
| Stationarity | Statistical properties (mean, variance, autocorrelation) don't change over time. |
| Simple / log return | (Pₜ/Pₜ₋₁ − 1) / ln(Pₜ/Pₜ₋₁). |
| Autocorrelation | Correlation of a series with its own past values. |
| Lag feature | A past value used as a feature (yesterday's return). |
| Rolling feature | A statistic over a trailing window (20-day volatility). |
| ADF test | Tests the null hypothesis that a series has a unit root (non-stationary). |
| KPSS test | Tests the null hypothesis that a series is stationary. |
| Expanding vs rolling window | Train on all past data vs only the most recent fixed window. |
| Purging | Removing training rows whose label window overlaps the test period. |
| Embargo / gap | A buffer of time between train and test to stop leakage through autocorrelation. |
| Regime change | A shift in market behaviour (e.g. a crisis) that changes relationships. |
| Backtest overfitting | Finding a strategy that only works on the history it was tuned on. |

### MLOps
| Term | One-line definition |
|---|---|
| Experiment tracking | Logging params, metrics, code version, data version and artifacts per run. |
| MLflow | Open-source tool for tracking, packaging and registering models. |
| Model registry | Versioned catalogue of models with aliases/stages and approval status. |
| Feature store | System serving consistent features for training (offline) and inference (online). |
| Point-in-time join | Joining each label only to feature values known at that label's timestamp. |
| Training–serving skew | Features computed differently in training and production. |
| Batch inference | Scoring many records on a schedule. |
| Real-time inference | Scoring a request synchronously at low latency. |
| Data drift (covariate shift) | The input distribution P(X) changes. |
| Concept drift | The relationship P(y \| X) changes. |
| Prior / label shift | The class balance P(y) changes. |
| PSI | Population Stability Index: binned measure of how much a distribution shifted. |
| KS test | Two-sample test: maximum gap between two cumulative distributions. |
| Champion / challenger | Current production model vs a candidate being evaluated. |
| Shadow deployment | New model scores live traffic but its outputs aren't used. |
| Canary release | Route a small share of traffic to the new model first. |
| A/B test | Randomly split traffic between variants and compare outcomes statistically. |
| Multi-armed bandit | Adaptive allocation that shifts traffic toward the better variant during the test. |
| SageMaker Pipelines | AWS service for defining ML workflows as DAGs of processing/training/registration steps. |

### Statistics
| Term | One-line definition |
|---|---|
| Distribution | Describes how likely each value of a random variable is. |
| Fat tails (kurtosis) | Extreme values occur more often than a normal distribution predicts. |
| Central limit theorem | Averages of many independent samples are approximately normal. |
| Null hypothesis (H₀) | The default "no effect" claim a test tries to reject. |
| p-value | Probability of a result at least this extreme if H₀ were true. |
| Significance level (α) | The false-positive rate you accept, often 0.05. |
| Type I / Type II error | False positive (reject a true H₀) / false negative (miss a real effect). |
| Power | Probability of detecting an effect that really exists (1 − Type II rate). |
| Confidence interval | A range built by a procedure that captures the true value in, say, 95% of repeats. |
| Standard error | Standard deviation of an estimate (e.g. of a mean, σ/√n). |
| Multiple comparisons | Running many tests inflates the chance of false positives. |
| Bonferroni / Benjamini–Hochberg | Control family-wise error / control false discovery rate. |
| Pearson / Spearman correlation | Linear correlation / rank (monotonic) correlation. |
| Confounder | A variable that drives both cause and effect, creating a spurious link. |
| Minimum detectable effect (MDE) | The smallest true difference an experiment is sized to detect. |

---
## 1. ML basics

### 1.1 Kinds of learning

**Definition.** Machine learning is building systems that learn patterns from data instead of following hand-written rules. The main paradigms differ in what feedback the learner gets: **supervised** (correct answers), **unsupervised** (none), **self-supervised** (answers manufactured from the data itself) and **reinforcement** (rewards for actions).

**Drill-down.**
- **Supervised learning.** Each training example is a pair (features x, label y), and the model learns a function f(x) ≈ y.
  - *Sub-types:* regression (y is a number) and classification (y is a category; binary, multi-class, or multi-label where several categories can be true at once).
  - *Mechanism:* define a loss that measures how wrong f(x) is, then adjust parameters to minimise it on training data.
- **Unsupervised learning.** Only x, no y. The model finds structure.
  - *Clustering* (group similar items: k-means, DBSCAN), *dimensionality reduction* (compress: PCA), *anomaly detection* (find what doesn't fit: isolation forest), *density estimation*.
- **Self-supervised learning.** A supervised loss, but the label is part of the input that was hidden.
  - *Masked modelling:* hide 15% of words and predict them (BERT).
  - *Next-token prediction:* predict the next word from the previous ones (GPT).
  - *Contrastive learning:* pull embeddings of related pairs together and push unrelated ones apart (how sentence-embedding models used in RAG are trained).
  - It is how every foundation model is pretrained, because unlabeled text is effectively unlimited.
- **Reinforcement learning (RL).** An agent observes a state, takes an action, gets a reward, and learns a *policy* (state → action) that maximises cumulative reward. Key terms: *reward* (scalar feedback), *policy* (the decision rule), *exploration vs exploitation* (trying new actions vs using known good ones). Used in RLHF for LLMs and in research on trade execution; rarely the first tool for a business problem because it needs a simulator or lots of safe interaction.
- **In-between paradigms.** *Semi-supervised:* few labels + many unlabeled rows. *Weak supervision:* noisy labels from rules or an LLM. *Active learning:* the model picks which examples humans should label next (the most uncertain ones).

| Paradigm | Feedback | Typical finance task | Typical algorithms |
|---|---|---|---|
| Supervised | Correct label per row | Predict default, earnings beat, sentiment | Logistic regression, GBM, fine-tuned BERT |
| Unsupervised | None | Segment clients, find odd trades, compress yield-curve moves | k-means, DBSCAN, PCA, isolation forest |
| Self-supervised | Hidden part of the input | Pretrain a language model on filings | BERT (MLM), GPT (next token), contrastive |
| Reinforcement | Reward after actions | Order execution research, RLHF | Q-learning, policy gradients, PPO |
| Weak / semi-supervised | Noisy or partial labels | LLM-labelled headlines → small classifier | Any supervised model + label cleaning |

**When to use what:** labels exist and are trustworthy → supervised. No labels and you need structure or outliers → unsupervised. Huge unlabeled corpus and you need representations → self-supervised (usually you *use* a pretrained model rather than pretrain one). Sequential decisions with a simulator → RL.

**Theoretical example.** One dataset, four framings. You have 1 million card transactions.
```
Supervised:      200 of them are confirmed fraud (labels) → train "P(fraud | transaction)".
Unsupervised:    no labels → isolation forest flags the 0.1% most unusual for review.
Self-supervised: hide the merchant category of each transaction and predict it from
                 the rest → the model learns a useful embedding of spending behaviour.
Reinforcement:   an agent decides "approve / decline / step-up auth" and is rewarded
                 for blocked fraud minus customer friction.
Weak supervision: an LLM reads the dispute notes and labels 20,000 cases "likely fraud",
                 then a small model is trained on those noisy labels.
```
**Analogy.** Supervised is studying with an answer key. Unsupervised is sorting a pile of photos with no instructions. Self-supervised is covering words in a book and guessing them. RL is learning a video game by playing it.

**Common traps / misconceptions.**
- "Unsupervised means no evaluation." You still need some labelled incidents or human review to know if the clusters/anomalies are useful.
- "LLMs are unsupervised." Pretraining is *self-supervised*; instruction tuning is supervised; RLHF is reinforcement learning.
- Using RL when a supervised model plus a decision rule would do.

### 1.2 Regression vs classification

**Definition.** **Regression** predicts a continuous number; **classification** predicts a discrete category. A classifier usually outputs a probability per class, and a **decision threshold** converts that probability into a decision.

**Drill-down.**
- **Regression.** Output ŷ ∈ ℝ. Losses: squared error (MSE), absolute error (MAE), Huber (MSE near zero, MAE for big errors). Variants: *quantile regression* (predict the 90th percentile, e.g. Value-at-Risk style), *Poisson regression* (counts).
- **Classification.**
  - *Binary:* beat/miss, default/no default. Output P(y=1).
  - *Multi-class:* exactly one of K classes (positive/neutral/negative sentiment). Output a probability vector via softmax.
  - *Multi-label:* several labels can be true (a headline about "M&A" and "earnings"). Independent sigmoid per label.
  - *Two steps:* **scoring** (produce a probability) and **deciding** (apply a threshold). Keep them separate: model quality lives in the score; business policy lives in the threshold.
- **Ordinal problems** (credit ratings AAA > AA > A) sit in between; you can treat them as classification, regression on the rank, or use ordinal models.

| | Regression | Classification |
|---|---|---|
| Output | Number | Class probability → class |
| Typical loss | MSE, MAE, Huber | Log loss (cross-entropy) |
| Typical metrics | MAE, RMSE, R², MAPE | Precision, recall, F1, ROC-AUC, PR-AUC, log loss |
| Finance example | Size of EPS surprise, next-month volatility | Beat vs miss, default vs not |
| Decision step | Often direct (forecast is used as-is) | Threshold chosen from business cost |

**Theoretical example.** Four companies before earnings:
```
Company   Consensus EPS   Model (regression)   Model (classification)
A         1.00            predicted 1.08       P(beat) = 0.81
B         2.50            predicted 2.47       P(beat) = 0.42
C         0.40            predicted 0.41       P(beat) = 0.55
D         3.10            predicted 3.30       P(beat) = 0.90

Threshold 0.5  → flag A, C, D as "beat".
Threshold 0.8  → flag only A and D (fewer but more confident calls).
```
Same model, two decision policies. The regression framing also tells you *by how much* (D is expected to beat by 0.20, C only by 0.01, which is within noise).

**Analogy.** Regression is a thermometer (gives a number). Classification is a smoke alarm (a sensor reading plus a sensitivity setting that decides when to ring).

**Common traps.**
- Treating 0.5 as a law of nature. It's only right if classes are balanced and errors cost the same.
- Rounding a regression to make a classifier and losing the probability information.
- Using linear regression for a 0/1 target: predictions go below 0 and above 1.

### 1.3 Train / validation / test, and cross-validation

**Definition.** The data is split into a **training set** to fit parameters, a **validation set** to make choices (hyperparameters, features, thresholds), and a **test set** used once for an unbiased estimate of performance on new data. **Cross-validation** rotates which portion is held out and averages the results, giving a more stable estimate.

**Drill-down.**
- **Why three sets:** every decision you make using a dataset fits your model a little to that dataset. Validation absorbs that optimism; the test set stays clean.
- **Split types.**
  - *Random split:* fine for i.i.d. data (independent, identically distributed rows).
  - *Stratified split:* keeps class proportions equal. Needed for imbalance.
  - *Group split:* all rows of one entity (company, customer, news story) go to one side, so the model can't memorise the entity.
  - *Time split:* train on the past, validate on the future. Mandatory for anything temporal.
- **Cross-validation variants.**
  - *k-fold:* split into k folds; train on k−1, validate on 1; rotate; average. Output: mean ± std.
  - *Stratified k-fold, GroupKFold, StratifiedGroupKFold.*
  - *Leave-one-out (LOO):* k = n; nearly unbiased but expensive and high variance.
  - *TimeSeriesSplit / walk-forward:* expanding past → next block (see §6.3).
  - *Nested CV:* an inner CV loop tunes hyperparameters, an outer loop estimates performance of the whole tuning procedure. Use it when reporting a number for a heavily tuned model on small data.
- **Choosing k:** 5 or 10 is the usual trade-off; larger k = less bias in the estimate, more compute and more variance.

| Scheme | Use when | Don't use when |
|---|---|---|
| Random k-fold | i.i.d. rows, enough data | Time order matters, grouped rows |
| Stratified k-fold | Imbalanced classes | Time order matters |
| GroupKFold | Many rows per company/customer | — |
| TimeSeriesSplit / walk-forward | Prices, fundamentals, news over time | Truly i.i.d. data (it wastes data) |
| Single hold-out | Very large data, expensive models | Small data (estimate too noisy) |
| Nested CV | Small data + heavy tuning, honest reporting | Large data (too expensive) |

**Theoretical example.** 10 rows, 5-fold CV (each fold holds out 2 rows):
```
Fold 1: train [3..10]        validate [1,2]     → AUC 0.71
Fold 2: train [1,2,5..10]    validate [3,4]     → AUC 0.68
Fold 3: train [1..4,7..10]   validate [5,6]     → AUC 0.74
Fold 4: train [1..6,9,10]    validate [7,8]     → AUC 0.66
Fold 5: train [1..8]         validate [9,10]    → AUC 0.71
Report: 0.70 ± 0.03
```
If those 10 rows are 10 consecutive quarters, folds 1–4 train on *later* quarters and validate on earlier ones. That's training on the future. The time-respecting version:
```
TimeSeriesSplit (expanding window):
Split 1: train Q1-Q4   | validate Q5-Q6
Split 2: train Q1-Q6   | validate Q7-Q8
Split 3: train Q1-Q8   | validate Q9-Q10
```
**Analogy.** Training data is homework, validation is the mock exams you use to adjust how you study, the test is the real exam. If you've seen the real exam questions, the grade tells you nothing.

**Code (after the theory).**
```python
import numpy as np
from sklearn.model_selection import KFold, TimeSeriesSplit

X = np.arange(10).reshape(-1, 1)        # 10 consecutive quarters
for tr, va in KFold(n_splits=5, shuffle=True, random_state=0).split(X):
    print("KFold   train", tr, "val", va)   # val sometimes before train: wrong for time
for tr, va in TimeSeriesSplit(n_splits=3, test_size=2).split(X):
    print("TSSplit train", tr, "val", va)   # always past -> future
```

**Common traps.**
- Peeking at the test set repeatedly ("one more look") until it's effectively a validation set.
- Preprocessing (scaling, imputing, PCA, target encoding) on all data before splitting.
- Reporting the best fold instead of the mean and spread.
- Random splits on time-ordered or grouped data.

### 1.4 Bias–variance, overfitting and underfitting

**Definition.** **Bias** is error from wrong or overly simple assumptions; **variance** is error from sensitivity to the particular training sample. Expected prediction error decomposes into **bias² + variance + irreducible noise**, and increasing model complexity typically lowers bias while raising variance. **Overfitting** is the high-variance failure (great on training, poor on new data); **underfitting** is the high-bias failure (poor on both).

**Drill-down.**
- **Bias.** Imagine retraining the model on many different training samples from the same world. Bias is how far the *average* prediction is from the truth. A straight line through a curved relationship is wrong on average no matter how much data you give it.
- **Variance.** How much the prediction jumps around between those retrained models. A 40-level decision tree changes completely if you swap a few rows.
- **Irreducible error.** Noise in the target itself (news no model could foresee). Financial targets have a lot of it, which is why realistic accuracy for many market predictions is only a little above chance.
- **Model complexity knobs:** polynomial degree, tree depth, number of features, number of boosting rounds, network size, regularization strength (inverse).
- **Diagnosis tools.**
  - *Train vs validation gap.*
  - *Learning curve vs training-set size:* if both curves plateau low → bias; if a big gap that narrows with more data → variance (more data helps).
  - *Validation curve vs a hyperparameter:* score vs depth shows the sweet spot.
- **Double descent (advanced aside):** very over-parameterised models (large neural nets) can see test error fall again after the interpolation point; classic U-shape intuition still holds for most tabular models.

| Training score | Validation score | Diagnosis | Fixes |
|---|---|---|---|
| Low | Low | Underfitting (high bias) | Better features, more flexible model, less regularization, train longer |
| High | Much lower | Overfitting (high variance) | More data, regularization, simpler model, fewer features, early stopping, bagging |
| High | Close to training | Good fit | Still check for leakage |
| Lower | Higher | Suspicious | Dropout/regularization only active in training, easier validation period, or leakage |

**Theoretical example 1 (complexity sweep).** Fitting next-quarter revenue growth from 30 noisy past points:
```
Model              Train RMSE   Validation RMSE   Verdict
Degree-1 line         4.1            4.3           underfits a bit (bias)
Degree-3 curve        2.9            3.1           sweet spot
Degree-15 curve       0.4            9.8           overfits (variance)

            error
              |  \                        /  validation
              |   \                    _/
              |    \___            ___/
              |        \__________/
              |  \___
              |      \_______
              |              \__________  training
              +-------------------------------> complexity
                 underfit    sweet spot    overfit
```
**Theoretical example 2 (decomposition with numbers).** True value at some point = 10. Train the same model type on 4 different samples and predict that point:
```
Simple model:   9, 9, 8, 10   → mean 9.0  → bias = -1.0, bias² = 1.00
                                variance = mean of (0,0,1,1) = 0.50 → total ≈ 1.50 + noise
Complex model:  13, 7, 11, 9  → mean 10.0 → bias = 0,   bias² = 0
                                variance = mean of (9,9,1,1) = 5.00 → total ≈ 5.00 + noise
```
The complex model is right *on average* but each individual fit is far off. That's variance.

**Analogy.** Darts. High bias: tight cluster, but off-centre. High variance: centred on average but scattered all over. You want tight *and* centred. A high-bias student learned one formula and applies it to everything; a high-variance student memorised last year's answers.

**Why finance overfits easily:** low signal-to-noise, few independent samples (10 years ≈ 40 quarters per company), regime changes, and many people testing many features on the same history.

**Common traps.**
- Saying "more data fixes overfitting and underfitting". It helps variance, not bias.
- Judging fit from training metrics alone.
- Assuming a complex model is always better because it wins on training data.

### 1.5 Regularization

**Definition.** Regularization is any technique that constrains a model to reduce overfitting, most commonly by adding a penalty on parameter size to the loss: **L1** (sum of absolute weights) drives some weights to exactly zero, **L2** (sum of squared weights) shrinks all weights smoothly. In neural nets, **dropout** and **early stopping** are also standard regularizers.

**Drill-down.**
- **Penalised loss:** Loss = data loss + λ·penalty. λ (lambda / alpha) is the strength; larger λ = simpler model.
- **L2 / Ridge / weight decay.**
  - Penalty λ·Σw². Gradient of the penalty is 2λw, so big weights get pulled hard and small weights gently. Weights shrink but rarely reach zero.
  - Handles correlated features well: spreads weight across them.
  - Bayesian view: a Gaussian prior on weights centred at zero.
- **L1 / Lasso.**
  - Penalty λ·Σ|w|. The pull toward zero is a constant λ regardless of size, so any feature whose benefit is smaller than λ goes to exactly zero → built-in feature selection.
  - With correlated features it picks one somewhat arbitrarily.
  - Bayesian view: a Laplace prior.
  - Geometric view: the L1 constraint region is a diamond whose corners lie on the axes; the loss contours usually touch it at a corner, where some weights are zero. The L2 region is a circle with no corners.
- **Elastic Net:** α·L1 + (1−α)·L2. Sparse like Lasso, stable with correlated groups like Ridge.
- **Dropout.** During training, each activation is zeroed with probability p, and survivors are scaled by 1/(1−p) ("inverted dropout") so the expected value is unchanged. At inference dropout is off (`model.eval()`). Effect: like training an ensemble of thinned networks; prevents co-adaptation.
- **Early stopping.** Monitor validation loss each epoch/boosting round; keep the best checkpoint; stop after `patience` rounds without improvement.
- **Other regularizers:** tree constraints (max depth, min samples per leaf), subsampling rows/columns, data augmentation, label smoothing, noise injection, smaller models, fewer features.

| Technique | Where | Effect | Pick it when |
|---|---|---|---|
| L2 | Linear models, NNs (weight decay) | Shrinks all weights | Many small, correlated signals |
| L1 | Linear models | Zeroes some weights | You want feature selection / sparsity |
| Elastic Net | Linear models | Both | Correlated groups + want sparsity |
| Dropout | Neural nets | Random unit removal | Large NNs overfitting |
| Early stopping | GBMs, NNs | Limits training time | Almost always |
| Tree constraints | Trees/GBMs | Limits complexity | Trees overfitting |

**Theoretical example 1 (one weight, by hand).** Suppose the data alone wants weight w = 0.3, with data loss (w − 0.3)². Add a penalty with λ = 1.
```
L2: minimise (w - 0.3)² + 1·w²
    derivative 2(w - 0.3) + 2w = 0  →  w = 0.3 / (1 + 1) = 0.15      (shrunk, not zero)

L1: minimise (w - 0.3)² + 1·|w|
    for w > 0: 2(w - 0.3) + 1 = 0  →  w = -0.2  → not > 0, contradiction
    so the minimum is at w = 0 exactly                               (feature dropped)
    general rule (soft-thresholding): w = sign(w₀)·max(0, |w₀| − λ/2)
```
A feature that only "wanted" 0.3 isn't worth the constant L1 fee, so it's removed. A feature that wanted 2.0 would survive as 1.5.

**Theoretical example 2 (dropout).** A layer outputs [2.0, 1.0, 4.0, 3.0], p = 0.5.
```
random mask:      [1,   0,   1,   0  ]
after mask:       [2.0, 0,   4.0, 0  ]
scale by 1/(1-p): [4.0, 0,   8.0, 0  ]   ← expected value per unit stays the same
next step, new mask, different units dropped. At inference: no mask, no scaling.
```
**Analogy.** L2 is a tax proportional to position size: you keep everything, just smaller. L1 is a fixed fee per position: small positions aren't worth it, so you close them. Dropout is a team where random members are absent each day, so no one becomes a single point of failure.

**Code.**
```python
import numpy as np
from sklearn.linear_model import Lasso, Ridge
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

rng = np.random.default_rng(0)
X = rng.normal(size=(500, 10))                                  # 10 candidate ratios
y = 3*X[:, 0] - 2*X[:, 1] + rng.normal(size=500)                # only 2 matter
for m in (Ridge(alpha=1.0), Lasso(alpha=0.1)):
    print(type(m).__name__, make_pipeline(StandardScaler(), m).fit(X, y)[-1].coef_.round(2))
```

**Common traps.**
- In scikit-learn `LogisticRegression` and `SVC`, **C = 1/λ**: smaller C = *stronger* regularization.
- Penalties assume comparable feature scales; scale first or the penalty hits features unevenly.
- Forgetting `model.eval()` in PyTorch so dropout stays on at inference.
- In Adam, L2-via-the-loss is not the same as weight decay; that's why AdamW exists (§4.3).

### 1.6 Data leakage (the number-one finance trap)

**Definition.** **Data leakage** is when information that would not be available at prediction time is used during training or evaluation, producing performance estimates that are too optimistic. In finance the dominant form is **look-ahead bias**: using data timestamped after the moment the prediction would have been made.

**Drill-down.**
- **Two families.**
  - *Feature/target leakage:* the inputs contain the answer (directly or through a consequence of it).
  - *Train–test contamination:* information from the evaluation set influences training (preprocessing fit on all data, duplicates, overlapping windows).
- **The finance catalogue.**
  1. **Target leakage.** Predicting default with "number of collection calls" (only happens after delinquency). Predicting an earnings beat with the announcement-day return.
  2. **Availability-date leakage.** Using Q3 fundamentals as known on 30 September when the 10-Q was filed on 4 November. Use the **filing / publication timestamp**, not the period-end date.
  3. **Restatement leakage.** The database today holds *restated* figures; the market in 2019 saw the original ones. Use **point-in-time** (as-first-reported) data. FactSet sells point-in-time datasets, so this point resonates.
  4. **Survivorship bias.** Training only on today's index constituents drops the companies that went bankrupt, so risky profiles look safe.
  5. **Preprocessing leakage.** Fitting scalers, imputers, PCA, target encoders or SMOTE on all data before splitting.
  6. **Label-window overlap.** A "20-day forward return" label on day t overlaps labels on days t+1..t+19; the last training rows share information with the first validation rows. Fix with **purging and an embargo** (§6.3).
  7. **Duplicates.** One news story syndicated by five outlets ends up in both train and test. Deduplicate (near-duplicate hashing) or split by story.
  8. **Rolling features that include the current row.** A moving average including today's close used to predict today's move.
  9. **Hyperparameter leakage.** Tuning on the test set.
- **How to prevent it.** Build features with an explicit "as-of" timestamp; use pipelines so preprocessing is fit per fold; time-based splits with gaps; point-in-time joins in the feature store; a "would I know this at 9:30 am on that day?" review of every feature.
- **How to detect it.** Results too good for the domain; one feature dominating importance; huge drop from backtest to live; a model that does well even with shuffled labels removed for a single suspicious feature (ablation).

**Theoretical example (look-ahead on a 6-day price series).** Goal: on each day's morning, predict whether today's close will be above yesterday's.
```
Day   Close   Target: up today?   MA3 incl. today (LEAKY)   MA3 of past 3 days (SAFE, shift 1)
1     100         -                      -                         -
2     102         1                      -                         -
3     101         0                    101.0                       -
4     105         1                    102.7                     101.0
5     104         0                    103.3                     102.7
6     108         1                    105.7                     103.3
```
The leaky column includes today's close, the very thing you're trying to predict. A rule "up if close is above its MA3" uses today's close directly, so a backtest looks brilliant. In the morning you don't know today's close yet. The safe column is the same MA computed only from days you've already seen, i.e. `.rolling(3).mean().shift(1)`.

**Theoretical example (availability date).**
```
Quarter end:   30 Sep        ← period-end date stored in many databases
10-Q filed:    04 Nov        ← first moment the market could know Q3 revenue
Signal date:   15 Oct        ← your backtest trades on Q3 revenue here = look-ahead
Correct: join on filing timestamp; on 15 Oct the latest known data is Q2.
```
**Analogy.** Grading a weather forecaster with a forecast they wrote after looking out the window.

**Code (preprocessing inside CV).**
```python
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score, TimeSeriesSplit

pipe = Pipeline([("impute", SimpleImputer(strategy="median")),
                 ("scale", StandardScaler()),
                 ("clf", LogisticRegression(max_iter=1000))])
# Fit-per-fold, past -> future, 5-row gap between train and validation:
# cross_val_score(pipe, X, y, cv=TimeSeriesSplit(n_splits=5, gap=5), scoring="roc_auc")
# WRONG: StandardScaler().fit_transform(X) before splitting
```

**Common traps.**
- Believing leakage is only a "bug". Most leakage is a *design* problem: features without timestamps.
- Thinking a time split alone fixes it; restatements and survivorship still leak.
- Ignoring leakage in LLM evaluation: test questions that appear in the model's training data or your few-shot examples.

### 1.7 Class imbalance

**Definition.** **Class imbalance** is when one class is much rarer than the others (fraud is often well under 1% of transactions). It makes accuracy misleading and can push models to ignore the rare class; it's handled with appropriate metrics, threshold tuning, class weights and resampling.

**Drill-down.**
- **Why it hurts.** The loss is dominated by the majority class, so "always predict legit" is a strong local optimum. Also, with few positives, every metric about positives is noisy.
- **Remedies, in the order I'd try them.**
  1. **Right metric:** precision, recall, PR-AUC, cost-weighted metrics; not accuracy.
  2. **Threshold tuning:** choose the threshold on validation data that minimises expected cost or meets a capacity limit (e.g. 500 alerts/day). Often enough by itself.
  3. **Class weights:** multiply the loss for the rare class. `class_weight="balanced"` sets weight_c = n / (k · n_c). XGBoost/LightGBM: `scale_pos_weight` ≈ negatives/positives. PyTorch: `BCEWithLogitsLoss(pos_weight=...)`.
  4. **Resampling (training folds only):**
     - *Random undersampling:* drop majority rows. Fast, loses data.
     - *Random oversampling:* duplicate minority rows. Can overfit those rows.
     - *SMOTE:* synthesise new minority points on the line between a minority point and one of its minority neighbours.
  5. **Reframe:** anomaly detection when positives are extremely rare or labels lag (chargebacks arrive weeks later).
  6. **Focal loss** (deep learning): down-weights easy examples so training focuses on hard ones.
- **Side effect:** weighting and resampling inflate predicted probabilities. If downstream needs true probabilities (expected loss = PD × LGD × EAD in credit), recalibrate on untouched validation data or correct for the sampling ratio.

| Method | Pros | Cons |
|---|---|---|
| Threshold tuning | Free, no retraining, directly ties to cost | Doesn't change what the model learned |
| Class weights | Simple, uses all data | Probabilities become miscalibrated |
| Undersampling | Fast training | Throws information away |
| Oversampling | Keeps all data | Overfitting duplicated rows |
| SMOTE | Smoother minority region | Synthetic points can be unrealistic; leaks if done before splitting |
| Anomaly detection | Works with few/no labels | Harder to evaluate, more false alarms |

**Theoretical example.** 1,000 transactions, 10 fraud.
```
"Always legit" model:  accuracy = 990/1000 = 99.0%, recall = 0/10 = 0%  → useless.

Balanced class weights:  w_legit = 1000/(2·990) ≈ 0.505
                         w_fraud = 1000/(2·10)  = 50
→ one missed fraud now costs as much as ~99 false alarms in the loss.

Threshold choice with business cost (missed fraud = $500, false alarm review = $10):
Threshold   TP   FN   FP    Cost = 500·FN + 10·FP
0.9          4    6    5    3000 + 50  = 3050
0.5          7    3   30    1500 + 300 = 1800
0.2          9    1  120     500 + 1200 = 1700   ← cheapest
0.05        10    0  400       0 + 4000 = 4000
```
**Analogy.** Airport security: almost no passengers carry anything dangerous, so "let everyone through" is 99.99% accurate and completely unacceptable. You tune the scanner's sensitivity to what a miss costs versus what a bag check costs.

**Code.**
```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import average_precision_score

X, y = make_classification(n_samples=20000, weights=[0.99], random_state=0)
X_tr, X_va, y_tr, y_va = train_test_split(X, y, stratify=y, test_size=0.3, random_state=0)
p = LogisticRegression(class_weight="balanced", max_iter=1000).fit(X_tr, y_tr).predict_proba(X_va)[:, 1]
print("PR-AUC", round(average_precision_score(y_va, p), 3), "vs baseline", round(y_va.mean(), 3))
thr = np.linspace(0.01, 0.99, 99)
cost = [500*((p < t) & (y_va == 1)).sum() + 10*((p >= t) & (y_va == 0)).sum() for t in thr]
print("cheapest threshold", round(thr[int(np.argmin(cost))], 2))
```

**Common traps.**
- Resampling the validation or test set (your metrics then describe a world that doesn't exist).
- SMOTE before the split.
- Reporting ROC-AUC alone on 0.1% positives (looks great while precision is terrible; see §3.2).
- Forgetting that the base rate in production may differ from training (prior shift).

### 1.8 Feature engineering, scaling, encoding, missing values

**Definition.** **Feature engineering** is transforming raw data into inputs that make the pattern easier for a model to learn. It includes creating features from domain knowledge, **scaling** numeric features to comparable ranges, **encoding** categorical variables as numbers, and **imputing** missing values, all fit on training data only.

**Drill-down.**
- **Creating features (finance).**
  - *Ratios:* debt/EBITDA, P/E, interest coverage. Ratios remove size effects.
  - *Changes and growth:* QoQ, YoY revenue growth.
  - *Surprises:* actual − consensus, often scaled by estimate dispersion (standardised unexpected earnings, SUE).
  - *Revisions:* how analyst estimates moved over the last 30/90 days.
  - *Rolling statistics:* 20-day volatility, 60-day momentum (always from the past only).
  - *Calendar:* days to next earnings date, month-end, holiday effects.
  - *Text-derived:* sentiment of recent headlines, count of "guidance cut" mentions, embedding of the latest earnings-call summary.
  - *Cross-sectional transforms:* rank or z-score each feature across all stocks on each date, so the model learns *relative* signals and isn't fooled by market-wide level shifts.
- **Scaling.**
  - *Standardization (z-score):* (x − μ)/σ. Default for linear models, SVM, k-NN, PCA, NNs.
  - *Min-max:* (x − min)/(max − min) → [0, 1]. Sensitive to outliers.
  - *Robust scaling:* (x − median)/IQR. Good for fat tails.
  - *Log / Box-Cox / Yeo-Johnson:* reduce skew (market cap, volume, transaction amount).
  - *Winsorizing / clipping:* cap at the 1st/99th percentile to tame extreme values.
  - Trees don't need scaling (splits only care about order).
- **Encoding categoricals.**
  - *One-hot:* one binary column per category. Good for low cardinality (11 GICS sectors). Linear models need it; drop one column to avoid perfect collinearity when there's an intercept.
  - *Ordinal:* integers that respect a real order (rating AAA=1, AA=2…).
  - *Target (mean) encoding:* replace a category with a smoothed mean of the target, computed **out-of-fold**. Smoothed value = (n·category_mean + m·global_mean)/(n + m), where m controls shrinkage for rare categories.
  - *Frequency/count encoding:* replace with how often the category appears.
  - *Hashing trick:* hash category to one of N buckets; fixed memory for huge cardinality.
  - *Learned embeddings:* for neural nets with very high cardinality (merchant IDs).
  - *Native support:* LightGBM, CatBoost.
- **Missing values.**
  - *Mechanisms:* MCAR (missing completely at random), MAR (missingness depends on other observed variables), MNAR (depends on the missing value itself, e.g. companies hide bad numbers). In finance, MNAR and "informative missingness" are common: no analyst coverage means a small, obscure company.
  - *Options:* drop rows (only if few and MCAR), mean/median imputation (fit on train), forward-fill in time series (from the past only), model-based imputation (KNNImputer, IterativeImputer), and a **missing-indicator** column.
  - GBMs (XGBoost/LightGBM) handle NaN natively by learning a default branch for missing values.

| Encoding | Cardinality | Model types | Leakage risk |
|---|---|---|---|
| One-hot | Low (<~50) | All | None |
| Ordinal | Any, ordered only | Trees; linear only if truly ordered | None |
| Target encoding | High | All | High unless out-of-fold + smoothing |
| Hashing | Very high | Linear, NNs | None (collisions instead) |
| Embeddings | Very high | NNs | None |
| Native categorical | Medium–high | LightGBM, CatBoost | Handled internally |

**Theoretical example 1 (standardization by hand).** Debt/EBITDA for three firms: 1, 2, 6.
```
mean = 3, std (population) = sqrt(((1-3)² + (2-3)² + (6-3)²)/3) = sqrt(14/3) ≈ 2.16
z = (1-3)/2.16 = -0.93,  (2-3)/2.16 = -0.46,  (6-3)/2.16 = 1.39
```
Without scaling, a k-NN using debt/EBITDA (range ~0–10) and revenue in dollars (range ~10⁶–10¹¹) would only ever "see" revenue.

**Theoretical example 2 (smoothed target encoding).** Default rate by industry; global default rate 5%, smoothing m = 10.
```
Industry    n loans   defaults   raw mean   smoothed = (n·mean + 10·0.05)/(n + 10)
Airlines        4         2        0.50      (2 + 0.5)/14   = 0.179
Utilities     400        12        0.03      (12 + 0.5)/410 = 0.030
```
Airlines' raw 50% comes from only 4 loans, so it's pulled most of the way back to the global rate. Utilities has enough data to keep its own rate. And each row's encoding must be computed without that row's own label (out-of-fold).

**Theoretical example 3 (informative missingness).**
```
Company   Analyst count   EPS-estimate dispersion
BigCo          25              0.04
MidCo           6              0.11
TinyCo          0              NaN     ← NaN means "nobody covers it", a signal
```
Imputing the median and adding `dispersion_missing = 1` lets the model learn that uncovered stocks behave differently.

**Analogy.** Feature engineering is a chef's prep work: same ingredients, but chopped, measured and seasoned so the cooking (the model) is easy. Scaling is converting everything to the same units before comparing.

**Common traps.**
- Fitting scalers/encoders/imputers on all data (leakage).
- One-hot encoding a 50,000-value ID column.
- Ordinal-encoding unordered categories for a linear model (the model thinks "Energy = 3" is three times "Tech = 1").
- Backward-filling time series (uses the future).
- Dropping all rows with missing values and silently removing the most interesting companies.

### Q&A — Section 1

**Basic**

**Q1. What is machine learning?**
Machine learning is getting a system to learn a pattern from data rather than coding the rules by hand. You define what "good" means with a loss function and let an algorithm adjust the model's parameters to minimise it on examples. For instance, instead of writing rules for which loans default, you train a model on thousands of past loans and their outcomes.

**Q2. What's the difference between supervised and unsupervised learning?**
Supervised learning learns from labeled examples; unsupervised learning finds structure without labels. In supervised learning every training row has the right answer, like whether each loan defaulted, and the model learns to predict it. In unsupervised learning you only have inputs, so you look for clusters, compressed representations or outliers, such as grouping funds by how their returns co-move.

**Q3. What is self-supervised learning and why does it matter for LLMs?**
Self-supervised learning creates the labels from the data itself, like predicting a hidden or next word. You can't hand-label trillions of tokens, but every sentence already contains its own "answer" for the next word. GPT-style models are pretrained by next-token prediction and BERT-style models by filling in masked tokens; fine-tuning and RLHF come after.

**Q4. What is reinforcement learning, and how is it different from supervised learning?**
Reinforcement learning trains an agent to choose actions that maximise cumulative reward, instead of learning from correct answers per example. The feedback is delayed and evaluative ("that was worth +3") rather than instructive ("the answer was B"), and the agent must balance exploring with exploiting. RLHF for LLMs is the best-known use; for most business prediction problems supervised learning is simpler and better.

**Q5. Regression or classification: predicting whether a company beats consensus EPS?**
That's binary classification: beat or miss. If the business wanted the size of the surprise, it would be regression on the surprise, usually scaled by price or estimate dispersion. I'd ask which decision the output feeds: a "likely beats" screen needs a well-ranked probability; a position-sizing model may want the magnitude.

**Q6. Why do we need separate validation and test sets?**
Because every decision made using a dataset leaks a little of it into the model. If I pick hyperparameters, features and thresholds on the validation set, the validation score becomes optimistic. The test set is used once at the end for an honest estimate; if I keep checking it and tweaking, it stops being a test set.

**Q7. What is cross-validation?**
Cross-validation estimates performance by repeatedly holding out a different part of the data, training on the rest, and averaging the scores. In 5-fold CV each row is validated exactly once and you report mean ± standard deviation, which is more stable than one split. For time series the folds must respect time order.

**Q8. What is overfitting, and how do you detect it?**
Overfitting is when a model learns noise specific to the training data, so it does well on training and badly on new data. You detect it from the gap between training and validation scores, ideally on a learning curve. For example, a deep tree might hit 0.99 training AUC and 0.62 validation AUC on earnings-beat prediction.

**Q9. What is underfitting?**
Underfitting is when the model is too simple to capture the real pattern, so it's poor on both training and validation data. A linear model on a strongly non-linear relationship, or a depth-1 tree, are typical. You fix it with better features, a more flexible model or less regularization.

**Q10. What is the bias–variance trade-off?**
Bias is error from being too simple; variance is error from being too sensitive to the specific training sample; making a model more flexible usually lowers bias and raises variance. Expected error is bias² + variance + irreducible noise, so you look for the complexity that minimises the sum. Random forests attack variance by averaging; boosting attacks bias step by step while regularization holds variance in check.

**Q11. What is regularization?**
Regularization is anything that constrains a model to reduce overfitting, most often a penalty on large weights added to the loss. L1 and L2 penalties, dropout, early stopping, limiting tree depth and data augmentation are all forms of it. The strength is a hyperparameter you tune on validation data.

**Q12. What's the difference between L1 and L2 regularization?**
L1 penalises the sum of absolute weights and drives some weights to exactly zero; L2 penalises the sum of squared weights and shrinks all of them smoothly. The reason is that L1's pull toward zero is constant, so small-benefit features get eliminated, while L2's pull fades as the weight shrinks. With 300 candidate ratios, Lasso tells me which survive; Ridge keeps all of them but tames the noisy ones.

**Q13. What is data leakage?**
Data leakage is when training or evaluation uses information that wouldn't be available at prediction time, so offline results are too good to be true. Examples are a scaler fit on all data, a feature caused by the label, or restated fundamentals that weren't public at the time. In finance it's mostly look-ahead bias, and it's the first thing I check when a backtest looks great.

**Q14. What is look-ahead bias?**
Look-ahead bias is using information in a backtest that was only published after the simulated decision time. The classic case is joining quarterly fundamentals on the period-end date instead of the filing date, which lets the model trade on numbers weeks before they were public. The fix is timestamping every feature with when it became known and using point-in-time data.

**Q15. What is class imbalance and why is accuracy misleading under it?**
Class imbalance means one class is much rarer than the other. Accuracy is misleading because a model that always predicts the majority class scores high while catching nothing; with 1% fraud, "never fraud" is 99% accurate with zero recall. So I use precision, recall, PR-AUC and cost-based metrics instead.

**Intermediate**

**Q16. Difference between stratified k-fold, GroupKFold and TimeSeriesSplit?**
Stratified k-fold keeps class proportions equal across folds, GroupKFold keeps every row of a group in the same fold, and TimeSeriesSplit always trains on the past and validates on the future. I use stratified for imbalanced i.i.d. data, group folds when one company has many rows, and time splits for anything temporal. They can be combined, for example a time split where each company only appears on one side.

**Q17. Name five ways data can leak in a financial model.**
First, joining fundamentals on period-end instead of filing date. Second, using restated rather than as-first-reported numbers. Third, survivorship bias from training only on companies alive today. Fourth, fitting scalers, imputers or target encoders on the full dataset before splitting. Fifth, overlapping forward-return labels across the train/validation boundary without purging or an embargo. A sixth is the same syndicated news story in both train and test.

**Q18. How do you handle a dataset with 1% positives?**
I start with a metric that reflects the rare class, like PR-AUC or recall at fixed precision, and tune the decision threshold on validation data using business costs. If that isn't enough, I add class weights, and only then try resampling, on training folds only. If downstream needs true probabilities, I recalibrate afterwards, because weighting and resampling inflate the predicted positive rate.

**Q19. What does SMOTE do, and what's the trap?**
SMOTE creates synthetic minority samples by interpolating between a minority point and one of its nearest minority neighbours. The trap is applying it before the split: synthetic points built from validation rows leak into training. Use it inside an `imblearn` pipeline so it runs only on each training fold, and know that with gradient boosting, class weights plus threshold tuning often do as well.

**Q20. When do you need feature scaling?**
You need it for models that use distances, dot products or penalties: regularized linear and logistic regression, SVM, k-NN, k-means, PCA and neural networks. Tree-based models don't, because splits depend only on the order of values. In finance I often prefer robust scaling or per-date cross-sectional ranking because the data is fat-tailed.

**Q21. One-hot vs target encoding for a high-cardinality categorical like merchant ID?**
For high cardinality I'd use target encoding, hashing or native categorical support rather than one-hot, which would create thousands of sparse columns. Target encoding must be computed out-of-fold and smoothed toward the global mean, or the feature contains the row's own label. A merchant with 4 transactions should get almost the global fraud rate, not its raw 50%.

**Q22. How do you handle missing values?**
First I ask why it's missing, because in finance missingness is often informative, like no analyst coverage signalling a small company. Then I impute something simple like the median, fit on training data only, and add a missing-indicator column. In time series I only forward-fill from the past, and with gradient boosting I can often leave NaNs for the model to route.

**Q23. What are MCAR, MAR and MNAR?**
They describe why data is missing: MCAR is missing completely at random, MAR is missing depending on other observed variables, and MNAR is missing depending on the unobserved value itself. They matter because simple imputation is only harmless under MCAR. A company not reporting a metric because it's bad is MNAR, so the missingness itself should become a feature.

**Advanced**

**Q24. Your validation score is higher than your training score. Why might that be?**
The usual causes are regularization that only applies during training, an easier validation period, or leakage. With dropout, training metrics come from a crippled network, so a small reverse gap is normal. In finance, a calm trending validation window can be easier than the training mix; a large gap, though, makes me check for duplicates or a feature built from future data.

**Q25. Why does target encoding leak and how does CatBoost avoid it?**
Plain target encoding includes each row's own label in its category mean, so the feature partly contains the answer, especially for rare categories. Out-of-fold encoding computes each row's value from other folds only. CatBoost uses ordered target statistics: it imposes a random ordering and encodes each row using only rows before it, which removes the self-leak.

**Q26. How do you choose a classification threshold?**
I pick it on validation data to optimise the business objective, not 0.5 by default. If a missed fraud costs 50 times a false alarm, I compute expected cost across thresholds and take the minimum; if operations can only review 500 alerts a day, I choose the threshold that yields 500 and report recall there. The threshold is versioned config and gets re-checked when the base rate drifts.

**Q27. What is nested cross-validation and when do you need it?**
Nested CV puts a hyperparameter-tuning CV loop inside an outer CV loop that estimates performance, so the reported score isn't biased by the tuning. Without it, the best score from tuning is optimistically selected. I'd use it on small datasets with heavy tuning; with large data a separate untouched test set does the same job more cheaply.

---
## 2. Algorithms, simply explained

### 2.1 Linear regression

**Definition.** Linear regression models a numeric target as a weighted sum of features plus an intercept, ŷ = b + w₁x₁ + … + wₙxₙ, and chooses the weights that minimise the sum of squared errors (ordinary least squares). Each coefficient is the expected change in the target for a one-unit change in that feature, holding the others fixed.

**Drill-down.**
- **Parts.** *Intercept b:* prediction when all features are 0. *Coefficients w:* slopes. *Residual:* yᵢ − ŷᵢ. *Loss:* SSE = Σ(yᵢ − ŷᵢ)².
- **How it's fit.**
  - *Closed form (normal equation):* w = (XᵀX)⁻¹Xᵀy. Exact, but inverting XᵀX is expensive with many features and unstable with collinearity.
  - *Gradient descent:* iterative; scales to large data.
- **Assumptions (needed for valid p-values/CIs, less so for prediction).** Linearity; independent errors; constant error variance (homoscedasticity); roughly normal errors; no severe multicollinearity. Financial data breaks several: fat tails, volatility clustering (heteroscedasticity), autocorrelation. That's why finance research uses robust (Newey–West) standard errors.
- **Variants.** Ridge (L2), Lasso (L1), Elastic Net, polynomial regression (linear in transformed features), quantile regression, robust regression (Huber), weighted least squares.
- **Multicollinearity.** When features are highly correlated (P/E and earnings yield), coefficients become unstable and can flip sign while predictions stay fine. Check with the variance inflation factor (VIF); fix with Ridge, dropping one, or PCA.
- **Pros:** fast, interpretable, a strong baseline, extrapolates linearly. **Limits:** misses non-linearity and interactions unless you engineer them; sensitive to outliers (squared loss).

**Theoretical example (fit three points by hand).** Analyst revisions x vs next-quarter surprise y: (1, 2), (2, 4), (3, 5).
```
x̄ = 2,  ȳ = 11/3 ≈ 3.667
slope w = Σ(x−x̄)(y−ȳ) / Σ(x−x̄)²
        = [(−1)(−1.667) + (0)(0.333) + (1)(1.333)] / [1 + 0 + 1] = 3.0/2 = 1.5
intercept b = ȳ − w·x̄ = 3.667 − 3.0 = 0.667
predictions: 2.167, 3.667, 5.167   residuals: −0.167, 0.333, −0.167
R² = 1 − SSE/SST = 1 − 0.167/4.667 ≈ 0.96
```
**Analogy.** Pulling a ruler through a scatter of points so it's as close to all of them as possible, with big misses punished extra because they're squared.

**Common traps.**
- Interpreting coefficients causally.
- Comparing coefficient sizes when features are on different scales (standardise first).
- Regressing one trending series on another (spurious regression, §8.6).

### 2.2 Logistic regression

**Definition.** Logistic regression is a linear classifier that models the **log-odds** of the positive class as a weighted sum of features and converts it to a probability with the sigmoid function, p = 1/(1 + e^(−z)). It is trained by minimising log loss, which is convex, so there's a single global optimum.

**Drill-down.**
- **Parts.** *Linear score z* = b + w·x. *Sigmoid:* maps z ∈ (−∞, ∞) to p ∈ (0, 1). *Log-odds:* ln(p/(1−p)) = z. *Odds ratio:* e^w, the multiplier on the odds per unit increase in a feature.
- **Training.** Log loss = −mean[y·ln p + (1−y)·ln(1−p)]; minimised by gradient methods (lbfgs, liblinear, saga). Regularized by default in scikit-learn (L2, C = 1.0).
- **Decision boundary:** linear in feature space (where z = 0 ⇔ p = 0.5).
- **Multi-class:** softmax (multinomial) regression or one-vs-rest.
- **Why finance loves it:** interpretable coefficients and odds ratios; stable; usually reasonably calibrated out of the box; regulators know it. Credit scorecards are often logistic regression on binned features using **Weight of Evidence (WoE)** encoding, then scaled to "points".
- **Limits:** can't model non-linearity/interactions without engineered features; sensitive to collinearity; perfect separation makes unregularized weights blow up.

| | Linear regression | Logistic regression |
|---|---|---|
| Target | Number | Probability of a class |
| Output range | (−∞, ∞) | (0, 1) |
| Loss | Squared error | Log loss |
| Coefficient meaning | Change in y per unit x | Change in log-odds per unit x |

**Theoretical example (score one applicant by hand).** Model: z = −3 + 1.2·missed_payment + 4·(DTI − 0.35).
```
Applicant: missed_payment = 1, DTI = 0.50
z = −3 + 1.2 + 4·0.15 = −3 + 1.2 + 0.6 = −1.2
p = 1/(1 + e^{1.2}) = 1/(1 + 3.32) ≈ 0.23   → 23% default probability
Odds ratio for missed_payment = e^{1.2} ≈ 3.3: a missed payment multiplies the odds of
default by 3.3 (odds, not probability).
```
**Analogy.** A points-based credit scorecard: add up points for each trait, then convert the total into a probability with a fixed S-shaped curve.

**Common traps.**
- Saying "logistic regression is a regression model, not a classifier".
- Reading an odds ratio as a probability ratio (they diverge when p is large).
- Forgetting that scikit-learn regularizes by default (C = 1).

### 2.3 Decision trees

**Definition.** A decision tree predicts by routing an example through a learned sequence of feature-threshold questions down to a leaf, which holds a prediction. It's grown greedily: at each node it chooses the split that most reduces impurity (Gini or entropy for classification, variance for regression).

**Drill-down.**
- **Parts.** *Root node*, *internal nodes* (questions), *branches*, *leaves* (predictions: majority class / class proportions, or mean for regression), *depth*.
- **Impurity measures.**
  - *Gini:* 1 − Σ pₖ². 0 = pure; 0.5 = 50/50 for two classes.
  - *Entropy:* −Σ pₖ log₂ pₖ. 0 = pure; 1 bit = 50/50.
  - *Variance / MSE:* for regression.
  - *Information gain* = parent impurity − weighted child impurity.
- **Growing algorithm (CART).** For every feature, for every candidate threshold, compute the weighted child impurity; take the best; recurse until a stopping rule (max_depth, min_samples_leaf, min_impurity_decrease) or pure leaves.
- **Pruning.** Pre-pruning = stopping rules; post-pruning = grow full then cut back (cost-complexity pruning, `ccp_alpha`).
- **Pros:** non-linear, captures interactions, no scaling, handles mixed types, readable when shallow. **Limits:** a single deep tree overfits and is unstable; axis-aligned splits; can't extrapolate.

**Theoretical example (Gini split by hand).** 10 loans, 4 defaulted.
```
Parent Gini = 1 − (0.4² + 0.6²) = 1 − 0.52 = 0.48

Candidate A: DTI > 0.4
  left  (DTI > 0.4): 4 loans, 3 default → Gini = 1 − (0.75² + 0.25²) = 0.375
  right (DTI ≤ 0.4): 6 loans, 1 default → Gini = 1 − ((1/6)² + (5/6)²) = 0.278
  weighted = 0.4·0.375 + 0.6·0.278 = 0.317    gain = 0.48 − 0.317 = 0.163

Candidate B: has_mortgage
  left 5 loans, 2 default → Gini 0.48;  right 5 loans, 2 default → Gini 0.48
  weighted = 0.48    gain = 0                 (useless split)

→ The tree splits on DTI > 0.4.
                    [10 loans, 40% default]
                    /                      \
          DTI > 0.4                      DTI ≤ 0.4
       [4 loans, 75%]                 [6 loans, 17%]
```
**Analogy.** A game of "20 questions", where each question is chosen to split the remaining possibilities as cleanly as possible.

**Common traps.** Trusting a single deep tree; reading its structure as stable truth (retrain on slightly different data and it changes).

### 2.4 Random forest (bagging)

**Definition.** A random forest is an ensemble of decision trees, each trained on a bootstrap sample of the rows and considering only a random subset of features at each split; predictions are averaged (regression) or voted (classification). Averaging many decorrelated, high-variance trees reduces variance without much increase in bias.

**Drill-down.**
- **Bagging (bootstrap aggregating).** Draw n rows *with replacement* from n; each sample contains about 63.2% unique rows, leaving about 36.8% "out-of-bag" (since (1 − 1/n)ⁿ → e⁻¹ ≈ 0.368).
- **Feature subsampling.** At each split only `max_features` random features are considered (√p is common for classification). This **decorrelates** the trees: otherwise every tree would split on the same strongest feature first, and averaging correlated trees helps much less.
- **Why averaging works.** The variance of an average of B trees with variance σ² and pairwise correlation ρ is ρσ² + (1 − ρ)σ²/B. More trees kill the second term; feature subsampling lowers ρ to shrink the first.
- **OOB score.** Each row is predicted by the trees that didn't see it, giving a free validation estimate (not valid for time series).
- **Key hyperparameters:** `n_estimators` (more is never worse, just slower), `max_features`, `max_depth` / `min_samples_leaf`, `class_weight`.
- **Pros:** strong with defaults, hard to badly overfit by adding trees, parallel training, robust to outliers. **Limits:** large models, slower inference, can't extrapolate, usually a bit less accurate than tuned boosting.

**Theoretical example.** Five trees vote on "will this company beat?":
```
Tree:     1     2     3     4     5
Vote:    beat  miss  beat  beat  miss   → 3/5 = 0.6 → predict beat (P ≈ 0.6)
Tree 2 never saw rows 4, 9, 13 (out-of-bag) → those rows are scored by trees that
didn't train on them, giving the OOB estimate.
```
**Analogy.** Asking 500 analysts who each saw a slightly different sample of history and were each forbidden from looking at some metrics, then averaging their views. The crowd is more reliable than any single analyst.

### 2.5 Gradient boosting (XGBoost, LightGBM, CatBoost)

**Definition.** Gradient boosting builds an ensemble of small decision trees **sequentially**, where each new tree is fit to the negative gradient of the loss with respect to the current predictions (for squared error, simply the residuals) and added with a small learning rate. It's gradient descent in function space, and it's the default strongest approach for tabular data.

**Drill-down.**
- **Algorithm, step by step.**
  1. Start with a constant prediction F₀ (mean of y for regression, log-odds of the base rate for classification).
  2. Compute pseudo-residuals rᵢ = −∂L/∂F(xᵢ).
  3. Fit a small tree hₘ to the residuals.
  4. Update Fₘ = Fₘ₋₁ + η·hₘ (η = learning rate, e.g. 0.05).
  5. Repeat for M rounds; stop early when validation loss stops improving.
- **Bagging vs boosting.**

| | Bagging (random forest) | Boosting (GBM) |
|---|---|---|
| Trees built | Independently, in parallel | Sequentially, each fixes the last |
| Tree type | Deep (low bias, high variance) | Shallow (high bias, low variance) |
| Mainly reduces | Variance | Bias |
| Overfits by adding trees? | No | Yes, so use early stopping |
| Tuning needed | Little | More (learning rate, depth, rounds) |

- **The three libraries.**

| | XGBoost | LightGBM | CatBoost |
|---|---|---|---|
| Key idea | Second-order (gradient + Hessian) split gain with explicit penalties on leaves and leaf weights | Histogram binning, **leaf-wise** growth, GOSS row sampling, exclusive feature bundling | **Ordered boosting** and ordered target statistics for categoricals; symmetric (oblivious) trees |
| Strength | Mature, robust, widely deployed | Speed and memory on millions of rows | Many categoricals, strong defaults |
| Watch out | Slower than LightGBM on huge data | Leaf-wise overfits small data; limit `num_leaves`, raise `min_child_samples` | Slower training on some workloads |

- **Key hyperparameters.** `learning_rate` (smaller + more trees = usually better, slower); `n_estimators` with **early stopping**; tree size (`max_depth`, `num_leaves`); `min_child_samples` / `min_child_weight`; `subsample` (rows) and `colsample_bytree` (columns); `reg_alpha`, `reg_lambda`; `scale_pos_weight` for imbalance; **monotonic constraints**.
- **Pros:** top accuracy on tabular data, handles missing values, mixed scales, interactions. **Limits:** sequential training, more tuning, can overfit, can't extrapolate, less interpretable than linear (use SHAP).

**Theoretical example (two boosting rounds by hand).** Predict EPS surprise (in cents) for three companies; y = [1, 3, 8]; learning rate η = 0.5; each tree is a stump.
```
Round 0: F₀ = mean(y) = 4           predictions [4, 4, 4]
         residuals = y − F = [−3, −1, 4]           SSE = 9 + 1 + 16 = 26
Round 1: stump splits {A, B} vs {C}: leaf values = mean residuals = −2 and 4
         F₁ = F₀ + 0.5·[−2, −2, 4] = [3, 3, 6]
         residuals = [−2, 0, 2]                    SSE = 4 + 0 + 4 = 8
Round 2: stump splits {A} vs {B, C}: leaf values −2 and 1
         F₂ = [3, 3, 6] + 0.5·[−2, 1, 1] = [2, 3.5, 6.5]
         residuals = [−1, −0.5, 1.5]               SSE = 1 + 0.25 + 2.25 = 3.5
```
Each tree only fixes what's still wrong, and the learning rate stops it from over-correcting.

**Analogy.** A team editing a report: the first writer drafts it; each later editor only fixes what's still wrong, making small careful edits rather than rewriting.

**Code.**
```python
# pip install lightgbm
import lightgbm as lgb
from sklearn.datasets import make_classification
from sklearn.model_selection import train_test_split
from sklearn.metrics import roc_auc_score

X, y = make_classification(n_samples=20000, n_features=30, weights=[0.95], random_state=0)
X_tr, X_va, y_tr, y_va = train_test_split(X, y, test_size=0.2, stratify=y, random_state=0)
m = lgb.LGBMClassifier(n_estimators=2000, learning_rate=0.03, num_leaves=31,
                       subsample=0.8, subsample_freq=1, colsample_bytree=0.8, verbose=-1)
m.fit(X_tr, y_tr, eval_set=[(X_va, y_va)], callbacks=[lgb.early_stopping(100, verbose=False)])
print(m.best_iteration_, round(roc_auc_score(y_va, m.predict_proba(X_va)[:, 1]), 3))
# Real projects: early-stop on validation, report on a separate test set.
```

**Common traps.** No early stopping; tuning `n_estimators` and `learning_rate` independently (they trade off); early-stopping on the test set; huge `num_leaves` on small data.

### 2.6 Support Vector Machines (SVM)

**Definition.** A support vector machine finds the decision boundary that separates classes with the **maximum margin**, the widest gap to the nearest training points. Only those nearest points, the **support vectors**, determine the boundary, and the **kernel trick** lets it learn non-linear boundaries by computing similarities as if in a higher-dimensional space.

**Drill-down.**
- **Hard margin:** perfectly separable data, no violations allowed. **Soft margin:** allows violations with a penalty controlled by **C** (large C = few violations, tighter fit, more overfitting; small C = wider margin, more regularization).
- **Loss:** hinge loss max(0, 1 − y·f(x)) + regularization on ‖w‖². Points beyond the margin on the right side contribute zero loss.
- **Margin width:** 2/‖w‖, so maximising margin = minimising ‖w‖.
- **Kernels:** linear, polynomial, RBF (Gaussian): K(x, x′) = exp(−γ‖x − x′‖²). γ controls how local each point's influence is (large γ = wiggly boundary).
- **Variants:** SVR (regression), one-class SVM (anomaly detection), LinearSVC (fast on sparse text).
- **Pros:** strong on medium-sized, high-dimensional data (text), robust margin. **Limits:** needs scaling; kernel SVMs scale roughly quadratically or worse with rows; no native probabilities (need Platt scaling); tuning C and γ.

**Theoretical example (1-D).**
```
legit at x = 1, 2        fraud at x = 5, 6
   L   L           F   F
---1---2---3---4---5---6---
          |←— margin 3 —→|
boundary at x = 3.5 (midway between 2 and 5); support vectors: x = 2 and x = 5.
Moving x = 1 or x = 6 changes nothing; moving x = 2 changes the boundary.
```
**Analogy.** Laying the widest possible road between two neighbourhoods; only the houses at the road's edge determine where it goes.

### 2.7 k-Nearest Neighbours (k-NN)

**Definition.** k-NN predicts for a new point by finding the k most similar training points under a distance metric and taking a majority vote (classification) or average (regression). It's a "lazy" learner: no training, all computation happens at prediction time.

**Drill-down.**
- **Parts.** *k* (small k = low bias/high variance; large k = smoother), *distance metric* (Euclidean, Manhattan, cosine), *weighting* (uniform vs distance-weighted votes).
- **Scaling is mandatory**; otherwise the largest-range feature dominates distances.
- **Speed:** naive search is O(n) per query; KD-trees/ball trees help in low dimensions; approximate nearest neighbour (ANN) indexes such as HNSW for large/high-dimensional data, which is exactly what vector databases do in RAG.
- **Curse of dimensionality:** in hundreds of dimensions, distances to the nearest and farthest points become similar, so "nearest" carries less meaning.
- **Pros:** simple, no training, naturally multi-class, decent baseline. **Limits:** slow and memory-heavy at inference, sensitive to scaling and irrelevant features.

**Theoretical example.** Predict whether a bond gets downgraded from its 5 nearest peers (k = 5):
```
Neighbour   distance   downgraded?
1           0.10       yes
2           0.15       no
3           0.20       yes
4           0.30       yes
5           0.40       no         → 3/5 yes → predict downgrade (P ≈ 0.6)
Scaling trap: features (leverage ≈ 0–10, issue size ≈ $10⁶–10⁹) unscaled → distance is
basically just "issue size", and leverage is ignored.
```
**Analogy.** Comparable-company analysis ("comps"): value a company by looking at the most similar ones.

### 2.8 Naive Bayes

**Definition.** Naive Bayes is a probabilistic classifier that applies Bayes' rule, P(class | features) ∝ P(class) · Π P(featureᵢ | class), under the "naive" assumption that features are conditionally independent given the class. It's very fast and a strong baseline for text classification.

**Drill-down.**
- **Parts.** *Prior* P(class); *likelihood* P(feature | class); *posterior* P(class | features); *evidence* (normalising constant).
- **Variants.** *Multinomial NB* (word counts, text); *Bernoulli NB* (word present/absent); *Gaussian NB* (continuous features assumed normal per class); *Complement NB* (better for imbalanced text).
- **Laplace (add-one) smoothing:** add a count to every word so an unseen word doesn't make a probability zero and wipe out the product.
- **Log space:** multiply many small probabilities → underflow, so sum log-probabilities instead.
- **Pros:** trains in one pass, works with little data, handles many features. **Limits:** independence assumption ignores word order and correlations ("not good"); probabilities are poorly calibrated (pushed to 0/1).

**Theoretical example.** Headline: "Company beats estimates, raises guidance". Words used: "beats", "guidance".
```
Priors:            P(pos) = 0.5,  P(neg) = 0.5
Likelihoods:       P(beats|pos) = 0.30   P(beats|neg) = 0.05
                   P(guidance|pos) = 0.20 P(guidance|neg) = 0.20
Unnormalised:      pos = 0.5·0.30·0.20 = 0.030
                   neg = 0.5·0.05·0.20 = 0.005
Posterior:         P(pos | headline) = 0.030/(0.030 + 0.005) ≈ 0.86
"guidance" appears equally in both classes, so it doesn't move the decision; "beats" does.
```
**Analogy.** A detective adding up independent clues, each one nudging the odds, without asking whether the clues are related.

### 2.9 k-means clustering

**Definition.** k-means partitions data into k clusters by alternating two steps, assigning each point to its nearest centroid and moving each centroid to the mean of its assigned points, until assignments stop changing. It minimises the within-cluster sum of squared distances (inertia).

**Drill-down.**
- **Algorithm (Lloyd's).** Initialise k centroids (k-means++ spreads them out) → assign → update → repeat. Converges to a local optimum, so run several initialisations (`n_init`).
- **Choosing k.** Elbow method (inertia vs k), silhouette score, gap statistic, or business needs.
- **Assumptions.** Clusters are roughly spherical, similar in size and density; Euclidean distance is meaningful (scale first).
- **Variants.** Mini-batch k-means (large data), k-medoids (uses actual points as centres, more robust to outliers), Gaussian mixture models (soft assignments, elliptical clusters).
- **Pros:** simple, fast, scalable. **Limits:** must choose k; sensitive to outliers, scale and initialisation; fails on non-convex shapes.

**Theoretical example (1-D by hand).** Points: 1, 2, 3, 10, 11, 12; k = 2; start centroids c₁ = 1, c₂ = 2.
```
Iteration 1 assign: 1→c₁;  2,3,10,11,12→c₂     update: c₁ = 1,  c₂ = 38/5 = 7.6
Iteration 2 assign: 1,2,3→c₁ (2 is 1 from c₁, 5.6 from c₂);  10,11,12→c₂
            update: c₁ = 2,  c₂ = 11
Iteration 3: assignments unchanged → converged. Clusters {1,2,3} and {10,11,12}.
```
**Analogy.** Placing k pizza shops in a town and repeatedly moving each shop to the centre of the customers who are closest to it.

### 2.10 DBSCAN

**Definition.** DBSCAN (Density-Based Spatial Clustering of Applications with Noise) forms clusters from regions of high point density: a point with at least `min_samples` points within radius `eps` is a core point, clusters grow by connecting core points that are within `eps` of each other, and points not reachable from any core point are labelled noise.

**Drill-down.**
- **Point types.** *Core* (dense neighbourhood), *border* (within eps of a core point but not dense itself), *noise* (label −1).
- **Parameters.** `eps` (neighbourhood radius; choose with a k-distance plot), `min_samples` (density requirement; scikit-learn counts the point itself).
- **Pros:** no k needed, finds arbitrary shapes, marks outliers. **Limits:** one global density, so it struggles when clusters have very different densities (HDBSCAN handles that); sensitive to eps; needs scaling.

| | k-means | DBSCAN |
|---|---|---|
| Need k? | Yes | No |
| Cluster shape | Round blobs | Any shape |
| Outliers | Forced into a cluster | Labelled noise |
| Key params | k | eps, min_samples |

**Theoretical example (1-D).** Points 1, 2, 3, 8, 9, 10, 20; eps = 1.5; min_samples = 3.
```
Point   neighbours within 1.5 (incl. self)   type
1       {1, 2}           → 2                border (near core 2)
2       {1, 2, 3}        → 3                core
3       {2, 3}           → 2                border
8       {8, 9}           → 2                border
9       {8, 9, 10}       → 3                core
10      {9, 10}          → 2                border
20      {20}             → 1                noise
Clusters: {1, 2, 3}, {8, 9, 10}; noise: {20}.
```
**Analogy.** Finding groups at a party by who's standing close together; the person alone by the window is "noise".

### 2.11 PCA (Principal Component Analysis)

**Definition.** PCA is a linear dimensionality-reduction technique that finds new orthogonal axes, the principal components, ordered by how much of the data's variance they capture. Projecting onto the top few components compresses the data while keeping as much variance as possible.

**Drill-down.**
- **Steps.** (1) Standardise features. (2) Compute the covariance matrix. (3) Find its eigenvectors (directions) and eigenvalues (variance along each). (4) Sort by eigenvalue. (5) Project the data onto the top k eigenvectors. In practice computed via SVD.
- **Key terms.** *Loadings:* the weights of original features in each component. *Explained variance ratio:* eigenvalue / sum of eigenvalues. *Scree plot:* explained variance by component.
- **Uses.** Compression, noise reduction, visualisation (2-D), removing multicollinearity, factor discovery.
- **Finance classics.** PCA on daily US Treasury yield changes: the first three components (level, slope, curvature) explain the vast majority of variance. PCA on stock returns: the first component is roughly "the market".
- **Variants.** Kernel PCA (non-linear), incremental PCA (big data), sparse PCA (interpretable loadings). t-SNE/UMAP are for visualisation, not features.
- **Pros:** fast, removes correlation, unsupervised. **Limits:** linear only; components can be hard to interpret; ignores the target (the top-variance direction may not be the predictive one); must be fit on training data only.

**Theoretical example.** Two standardised valuation features, P/E and EV/EBITDA, with correlation 0.9:
```
Covariance matrix  [[1.0, 0.9],
                    [0.9, 1.0]]
Eigenvalues: 1.9 and 0.1         → PC1 explains 1.9/2.0 = 95% of variance
PC1 direction ≈ [0.707, 0.707]   → "overall expensiveness" (both rise together)
PC2 direction ≈ [0.707, −0.707]  → "P/E high relative to EV/EBITDA" (5% of variance)
Keep PC1 → one feature instead of two, little information lost.
```
**Analogy.** Photographing a 3-D object from the angle that shows the most detail, then a second shot from the angle that shows the most of what's left.

### 2.12 Isolation Forest (anomaly detection)

**Definition.** Isolation Forest is an unsupervised anomaly detector that builds many random trees by choosing a random feature and a random split value at each node. Anomalies, being few and different, are isolated in fewer splits, so a short average path length means a high anomaly score.

**Drill-down.**
- **Mechanism.** Each tree is built on a small subsample (default 256 rows). Path length h(x) = number of splits to isolate x. Score s(x) = 2^(−E[h(x)]/c(n)), where c(n) is the average path length in a random tree of n points; s close to 1 = anomaly, well below 0.5 = normal.
- **`contamination`:** expected anomaly fraction; sets the score threshold for the −1/+1 labels.
- **Pros:** no labels, fast, scales to many features, no distance computations. **Limits:** axis-parallel splits struggle with some patterns; contamination is a guess; anomalies aren't always the business's "interesting" events.
- **Alternatives.**

| Method | Idea | Good for |
|---|---|---|
| Rolling z-score / MAD rule | Flag values far from the recent median | Single price feeds, first line of defence |
| Isolation Forest | Short isolation paths | Multi-feature tabular anomalies |
| Local Outlier Factor | Lower local density than neighbours | Clustered data with local outliers |
| One-class SVM | Boundary around normal data | Small/medium data |
| Autoencoder | High reconstruction error | High-dimensional/complex data |

**Theoretical example.** One-minute prices: 10.00, 10.10, 9.90, 10.05, 15.00.
```
Random split between min 9.90 and max 15.00, say at 12.3:
   left: {10.00, 10.10, 9.90, 10.05}     right: {15.00}  ← isolated after 1 split
Isolating 10.05 needs several more random splits inside [9.90, 10.10].
Averaged over many trees, 15.00 has the shortest path → highest anomaly score.
```
**Analogy.** In a game of "guess who" with random questions, the one person wearing a bright red hat gets singled out almost immediately.

**Code.**
```python
import numpy as np
from sklearn.ensemble import IsolationForest

rng = np.random.default_rng(0)
r = rng.normal(0, 0.01, 1000)                       # 1-minute returns
r[[100, 400, 750]] = [0.12, -0.09, 0.15]            # three bad ticks
X = np.column_stack([r, np.abs(r)])
iso = IsolationForest(contamination=0.003, random_state=0).fit(X)
print(np.where(iso.predict(X) == -1)[0])            # -1 = anomaly
```

### 2.13 When to use which

| Situation | Good first choice | Why |
|---|---|---|
| Tabular data, want accuracy (credit, earnings beat) | LightGBM / XGBoost / CatBoost | Best default on tabular data |
| Need interpretability / regulation | Logistic regression scorecard, or GBM + monotonic constraints + SHAP | Explainable reason codes |
| Tiny dataset | Regularized linear/logistic | Low variance |
| Text, quick baseline | TF-IDF + logistic regression or linear SVM | Fast, strong, cheap |
| Text, best accuracy at volume | Fine-tuned small transformer (FinBERT-style) | Context-aware, cheap per prediction |
| Text, no labels / changing taxonomy | LLM zero/few-shot | No training data needed |
| Unlabeled anomalies | Robust z-scores, isolation forest | No labels needed |
| Grouping without labels | k-means (round blobs), DBSCAN/HDBSCAN (odd shapes + noise) | |
| Many correlated features | PCA, or L1/Elastic Net | Compression / selection |
| Images, audio, long sequences, unstructured | Deep learning | Learns representations |

| Algorithm | Needs scaling | Handles non-linearity | Interpretability | Scales to millions of rows | Probabilities |
|---|---|---|---|---|---|
| Linear/logistic | Yes | No (without features) | High | Yes | Good (logistic) |
| Decision tree | No | Yes | High if shallow | Yes | Coarse |
| Random forest | No | Yes | Medium (SHAP) | Yes | OK |
| Gradient boosting | No | Yes | Medium (SHAP) | Yes | OK, calibrate |
| SVM (kernel) | Yes | Yes | Low | No | Needs calibration |
| k-NN | Yes | Yes | Medium | Slow at inference | Rough |
| Naive Bayes | No | Limited | Medium | Yes | Poorly calibrated |

**Common traps (Section 2)**
- Reading impurity-based feature importance as truth; it's biased toward high-cardinality/continuous features. Use permutation importance on validation data, or SHAP.
- Expecting trees to extrapolate.
- Forgetting scaling for SVM, k-NN, k-means, PCA.
- Using k-means for clusters that aren't round blobs.
- Interpreting coefficients when features are highly correlated.

### Q&A — Section 2

**Basic**

**Q28. What is linear regression and how are its coefficients found?**
Linear regression predicts a number as a weighted sum of features and finds the weights that minimise the sum of squared errors. That can be solved in closed form with the normal equation or iteratively with gradient descent. Each coefficient is the expected change in the target per unit change in its feature, holding the others fixed.

**Q29. Why is logistic regression called regression if it's a classifier?**
Because it regresses the log-odds of the class on the features with a linear model; the sigmoid then turns those log-odds into a probability. You get a classification by thresholding that probability. The coefficients are interpretable as odds ratios, which is why it's still standard in credit scoring.

**Q30. What is a decision tree and how does it choose a split?**
A decision tree is a learned flowchart of feature-threshold questions ending in leaf predictions. At each node it tries every feature and threshold and picks the one that most reduces impurity, measured by Gini or entropy for classification and variance for regression. It's greedy and, left unconstrained, overfits, so you limit depth or minimum samples per leaf.

**Q31. Gini impurity vs entropy?**
Both measure how mixed the classes are in a node, and both are zero for a pure node. Gini is 1 − Σp² and entropy is −Σp·log₂p; entropy penalises mixed nodes slightly more and is a bit slower to compute. In practice they produce very similar trees, so Gini is the common default.

**Q32. What is a random forest?**
A random forest is an ensemble of decision trees, each trained on a bootstrap sample of rows and considering a random subset of features at each split, with predictions averaged or voted. The randomness makes the trees disagree in different directions, so averaging cancels much of their variance. It's a robust baseline that works well with little tuning.

**Q33. Difference between bagging and boosting?**
Bagging trains models independently on bootstrap samples and averages them, which reduces variance; boosting trains models sequentially, each correcting the current ensemble's errors, which reduces bias. Random forest is the classic bagging method and XGBoost/LightGBM are boosting. Bagging rarely overfits by adding models; boosting does, so it needs early stopping.

**Q34. What is k-NN and what are its weaknesses?**
k-NN predicts from the k most similar training examples by voting or averaging. It needs scaling, is slow at prediction time without an index, and degrades in high dimensions because distances become less meaningful. Vector search in RAG is essentially k-NN over embeddings, made fast with approximate indexes like HNSW.

**Q35. What is PCA?**
PCA finds orthogonal directions that capture the most variance in the data, so you can keep the top few and compress the features. Mathematically they're eigenvectors of the covariance matrix, ordered by eigenvalue. On Treasury yield changes the first three components are level, slope and curvature; you must standardise first and fit only on training data.

**Q36. What is k-means and how do you choose k?**
k-means clusters data by assigning points to the nearest of k centroids and moving each centroid to its cluster's mean, repeating until stable. You choose k with the elbow method, silhouette scores, or business constraints. It assumes round, similar-size clusters and is sensitive to scale and outliers.

**Q37. Difference between k-means and k-NN?**
k-means is an unsupervised clustering algorithm; k-NN is a supervised prediction algorithm. In k-means, k is the number of clusters and the model learns centroids; in k-NN, k is the number of neighbours consulted and there's no training at all. The only thing they share is the letter k and the use of distances.

**Intermediate**

**Q38. Explain gradient boosting to a product manager.**
Gradient boosting builds a model as a team of small decision trees, where each new tree focuses on the cases the team still gets wrong. You start with a simple guess, look at the errors, fit a small tree to those errors, add a fraction of it, and repeat hundreds of times. The learning rate keeps each step small, and early stopping on validation data tells you when more trees stop helping.

**Q39. XGBoost vs LightGBM vs CatBoost?**
All three are gradient-boosted trees; the differences are engineering and defaults. XGBoost is the mature standard with explicit regularization and second-order splits; LightGBM uses histogram binning and leaf-wise growth, so it's very fast on millions of rows but needs `num_leaves` and `min_child_samples` controlled on small data; CatBoost handles categoricals natively with ordered target statistics and works well with little tuning. I'd pick LightGBM for large numeric data and CatBoost when there are many categoricals like industry, country and exchange.

**Q40. Why don't tree models need feature scaling?**
Because a split only asks whether a value is above a threshold, and any monotonic rescaling preserves the order of values, so the same splits remain available. That also makes trees robust to outliers in features. Scaling does matter for linear models, SVM, k-NN, k-means, PCA and neural nets.

**Q41. Why might impurity-based feature importance mislead you?**
It's computed on training data and is biased toward features with many possible split points, like continuous or high-cardinality ones, even when they're noise; a random ID column can rank high. I prefer permutation importance on held-out data or SHAP values. With correlated features, importance gets shared or arbitrarily assigned between them, so I interpret groups, not single features.

**Q42. What is the kernel trick in SVMs?**
The kernel trick lets an SVM learn non-linear boundaries by computing similarities between points as if they'd been mapped into a higher-dimensional space, without ever building that space. The RBF kernel, for example, corresponds to an infinite-dimensional feature space. It works because the SVM's optimisation only needs dot products between points.

**Q43. Naive Bayes assumes independent features, which is false. Why does it still work?**
Because classification only needs the ranking of classes to be right, not the exact probabilities, and the independence errors often affect all classes similarly. It's fast and strong for text with little data. The cost is badly calibrated probabilities, so I use it as a baseline, not where the probability is consumed directly.

**Q44. How does Isolation Forest detect anomalies?**
It builds random trees with random splits, and anomalies, being rare and different, get isolated after very few splits while normal points take many. The average path length across trees becomes the anomaly score. It needs no labels, which suits price-feed glitches or new fraud patterns; you set `contamination` to roughly the expected anomaly rate and validate on known incidents.

**Q45. DBSCAN vs k-means?**
k-means needs k, assumes round clusters and forces every point into a cluster; DBSCAN needs a radius and density threshold, finds arbitrarily shaped clusters and labels sparse points as noise. DBSCAN is better when you also want outliers, but it struggles when clusters have very different densities, where HDBSCAN is the usual fix.

**Advanced**

**Q46. Can a random forest or gradient boosting model extrapolate?**
No. Tree predictions are averages of training targets in leaves, so they can't go outside the range seen in training. A price-forecasting tree that never saw a price above 200 will never predict 205. That's another reason to model returns or changes rather than levels, or to add a linear component when extrapolation matters.

**Q47. Why does feature subsampling help a random forest?**
It decorrelates the trees. The variance of an average of trees is roughly ρσ² + (1 − ρ)σ²/B, so adding trees only removes the second term; if every tree splits on the same dominant feature, ρ stays high and averaging helps little. Forcing each split to consider a random subset lowers ρ and makes the ensemble much better.

**Q48. What are monotonic constraints and why do risk teams like them?**
A monotonic constraint forces the prediction to only move in one direction as a feature increases, holding others fixed. In credit you can require default probability never to decrease as debt-to-income rises. It encodes domain knowledge, reduces overfitting to noisy patterns and makes explanations defensible to regulators; XGBoost, LightGBM and CatBoost all support it.

**Q49. How would you explain a single prediction from a gradient-boosted model?**
I'd use SHAP values, which split one prediction into additive contributions from each feature relative to a baseline. For a declined loan you could say debt-to-income pushed the predicted risk up the most, followed by a recent missed payment. TreeSHAP computes this exactly and quickly for tree models; I'd add that SHAP explains the model, not real-world causation.

---
## 3. Metrics and choosing them from business cost

### 3.1 Confusion matrix, accuracy, precision, recall, F1

**Definition.** A **confusion matrix** tabulates a classifier's predictions against actual outcomes into true positives, false positives, false negatives and true negatives. **Precision** is the share of predicted positives that are correct, **recall** is the share of actual positives that are caught, and **F1** is their harmonic mean.

**Drill-down.**
- **The four cells.**
  - *TP:* flagged fraud, was fraud. *FP (Type I error):* flagged fraud, was legit (false alarm). *FN (Type II error):* missed a fraud. *TN:* correctly left alone.
- **Derived metrics.**

| Metric | Formula | Plain question it answers | Use when |
|---|---|---|---|
| Accuracy | (TP+TN)/All | How often am I right overall? | Balanced classes, equal error costs |
| Precision (PPV) | TP/(TP+FP) | When I raise an alert, how often is it real? | False alarms are expensive (analyst time, customer friction) |
| Recall (sensitivity, TPR) | TP/(TP+FN) | Of all real cases, how many did I catch? | Misses are expensive (fraud, default, compliance) |
| Specificity (TNR) | TN/(TN+FP) | Of all normal cases, how many did I leave alone? | Medical-style screening, ROC analysis |
| FPR | FP/(FP+TN) | What share of normal cases do I bother? | ROC curve x-axis |
| F1 | 2PR/(P+R) | Balanced single number for P and R | Imbalanced, no explicit costs |
| Fβ | (1+β²)PR/(β²P+R) | F with recall β times as important | β = 2 when recall matters more |

- **Why the harmonic mean?** It punishes imbalance between P and R: P = 1.0, R = 0.01 gives arithmetic mean ≈ 0.5 but F1 ≈ 0.02.
- **Precision–recall trade-off.** Lowering the threshold catches more positives (recall ↑) but adds false alarms (precision ↓). Every point on that curve is the same model with a different threshold.
- **Multi-class averaging.** *Macro* = unweighted mean of per-class scores (treats rare classes equally); *micro* = pool all TP/FP/FN (dominated by big classes); *weighted* = mean weighted by class support. For 3-class sentiment with few "negative" headlines, macro-F1 exposes poor performance on the rare class.

**Theoretical example (100 transactions).** 10 are fraud. The model flags 12, of which 8 are real fraud.
```
                      Predicted fraud   Predicted legit   Total
Actual fraud              TP = 8           FN = 2           10
Actual legit              FP = 4           TN = 86          90
Total                        12               88           100

Accuracy    = (8 + 86)/100      = 94.0%
Precision   = 8/12              = 66.7%   ("2 of every 3 alerts are real")
Recall      = 8/10              = 80.0%   ("we catch 4 of every 5 frauds")
Specificity = 86/90             = 95.6%
FPR         = 4/90              = 4.4%
F1          = 2·0.667·0.8/(0.667 + 0.8) = 1.067/1.467 ≈ 0.727

Baseline "always legit": accuracy 90%, recall 0%, precision undefined.
At real fraud rates (say 0.1%), "always legit" is 99.9% accurate.
```
**Analogy.** A fishing net. Precision: how much of what's in the net is the fish you wanted (vs boots and weeds). Recall: how many of the fish in the lake you actually caught. A bigger net catches more fish (recall) and more boots (precision falls).

**Code.**
```python
from sklearn.metrics import confusion_matrix, classification_report
y_true = [1]*10 + [0]*90
y_pred = [1]*8 + [0]*2 + [1]*4 + [0]*86
print(confusion_matrix(y_true, y_pred, labels=[1, 0]))   # [[TP FN] [FP TN]]
print(classification_report(y_true, y_pred, digits=3))
```

**Common traps.**
- scikit-learn's `confusion_matrix` default order is [[TN, FP], [FN, TP]] (labels sorted 0, 1). Check the layout before reading it.
- Reporting precision without the base rate; 67% precision means a lot more when fraud is 0.1% than when it's 30%.
- Comparing F1 across datasets with different prevalence.

### 3.2 ROC-AUC vs PR-AUC

**Definition.** The **ROC curve** plots true positive rate against false positive rate across all thresholds, and **ROC-AUC** equals the probability that a randomly chosen positive is scored higher than a randomly chosen negative. The **precision–recall curve** plots precision against recall, and its area (**PR-AUC**, usually computed as average precision) focuses on performance on the positive class, with a random-model baseline equal to the positive rate.

**Drill-down.**
- **ROC-AUC.**
  - Threshold-independent ranking quality. 0.5 = random, 1.0 = perfect ranking.
  - Uses FPR = FP/(all negatives). With 99,900 negatives, adding 500 false alarms barely moves FPR, so ROC-AUC can look excellent while alerts are mostly false.
  - Insensitive to class prevalence by construction, which is good for comparing across datasets and bad for judging usefulness on rare events.
- **PR-AUC / average precision (AP).**
  - Precision has FP in the denominator relative to *flagged* items, so false alarms hurt directly.
  - Baseline = prevalence (0.001 for 0.1% fraud), so a PR-AUC of 0.30 can be a big improvement.
  - Depends on prevalence, so you can't compare PR-AUC across datasets with different base rates.
- **Neither measures calibration** (§3.3): you can multiply all scores by 0.1 and AUC doesn't change.
- **Partial AUC / recall at fixed precision:** what operations usually care about ("recall at 90% precision", "precision in the top 500 alerts").

| | ROC-AUC | PR-AUC (average precision) |
|---|---|---|
| Axes | TPR vs FPR | Precision vs recall |
| Random baseline | 0.5 | Prevalence |
| Sensitive to imbalance | Little (can look rosy) | Yes (reflects false-alarm burden) |
| Best for | Balanced-ish data, comparing rankers across datasets | Rare positives: fraud, default, anomalies |
| Interpretation | P(random positive ranked above random negative) | Average precision across recall levels |

**Theoretical example (AUC by counting pairs).** Two positives with scores 0.9 and 0.4; three negatives with scores 0.7, 0.3, 0.2.
```
Pairs (positive vs negative), count where positive scores higher:
0.9 vs 0.7 ✓   0.9 vs 0.3 ✓   0.9 vs 0.2 ✓
0.4 vs 0.7 ✗   0.4 vs 0.3 ✓   0.4 vs 0.2 ✓
ROC-AUC = 5/6 ≈ 0.83
```
**Theoretical example (rosy ROC on rare events).** 100,000 transactions, 100 fraud. At some threshold the model catches 80 fraud and raises 1,000 false alarms.
```
TPR = 80/100 = 0.80        FPR = 1000/99,900 ≈ 0.01   → a great-looking ROC point
Precision = 80/1080 ≈ 0.074 → 93% of alerts are false; the PR curve shows this honestly.
```
**Analogy.** ROC asks "can you put the guilty ahead of the innocent in a line-up?" PR asks "when you point at someone, how often are you right?" With a million innocents and ten guilty, being good at the first doesn't guarantee the second.

**Common traps.** Celebrating 0.98 ROC-AUC on 0.1% fraud; comparing PR-AUC across different prevalences; using `predict` (labels) instead of `predict_proba` (scores) to compute AUC.

### 3.3 Log loss and calibration

**Definition.** **Log loss** (binary cross-entropy) is the average negative log of the probability the model assigned to the true outcome; it rewards confident correct predictions and heavily penalises confident wrong ones. A model is **calibrated** when its predicted probabilities match observed frequencies: of all cases predicted at 20%, about 20% actually happen.

**Drill-down.**
- **Log loss formula:** −(1/n) Σ [yᵢ ln pᵢ + (1 − yᵢ) ln(1 − pᵢ)]. Lower is better. It's a *proper scoring rule*: it is minimised by reporting your true belief, so it rewards both ranking and calibration.
- **Brier score:** mean of (pᵢ − yᵢ)². Also proper; bounded in [0, 1]; less brutal on confident errors.
- **Calibration vs discrimination.** *Discrimination* = ranking positives above negatives (AUC). *Calibration* = probabilities mean what they say. A model can rank perfectly and be badly calibrated, and vice versa.
- **Checking calibration.** *Reliability diagram:* bin predictions (0–0.1, 0.1–0.2, …) and plot mean predicted vs observed rate; perfect = diagonal. *Expected calibration error (ECE):* weighted average gap.
- **Fixing calibration (fit on held-out data).**
  - *Platt scaling:* fit a logistic regression on the model's score. Few parameters, good with little data, assumes a sigmoid-shaped distortion.
  - *Isotonic regression:* a flexible monotonic step function. Needs more data; can overfit small sets.
  - *Temperature scaling:* divide neural-net logits by a learned T; standard for deep nets.
- **Which models are miscalibrated?** Naive Bayes and boosted trees often push to extremes; SVMs output no probability; random forests avoid extremes; logistic regression is usually close; class weighting/resampling distorts any of them.
- **When calibration matters:** whenever the number is used as a probability: credit expected loss (PD × LGD × EAD), pricing, combining model outputs, risk limits, "70% confidence" shown to users, LLM-judge confidence.

**Theoretical example (log loss).** True outcome = default (y = 1).
```
Predicted p = 0.9  → loss = −ln(0.9)  = 0.105
Predicted p = 0.6  → loss = −ln(0.6)  = 0.511
Predicted p = 0.1  → loss = −ln(0.1)  = 2.303
Predicted p = 0.01 → loss = −ln(0.01) = 4.605   ← confident and wrong: punished hard
```
**Theoretical example (reliability table).**
```
Predicted bin   # loans   mean predicted   observed default rate
0.0–0.1           5,000        0.04               0.05
0.1–0.2           2,000        0.15               0.24      ← under-predicting
0.2–0.4             800        0.30               0.45      ← under-predicting
A bank setting loss reserves from these PDs would under-reserve. Recalibrate.
```
**Analogy.** A weather forecaster is calibrated if it rains on about 30% of the days they say "30% chance of rain". A forecaster who ranks days perfectly but always says 90% or 10% is useful for ranking and terrible for deciding whether to carry an umbrella.

**Code.**
```python
from sklearn.calibration import CalibratedClassifierCV, calibration_curve
# base = any fitted-or-unfitted classifier
# cal = CalibratedClassifierCV(base, method="isotonic", cv=5).fit(X_train, y_train)
# frac_pos, mean_pred = calibration_curve(y_val, cal.predict_proba(X_val)[:, 1], n_bins=10)
```

**Common traps.** Calibrating on the training data; using isotonic on a few hundred rows; assuming high AUC means good probabilities; forgetting to recalibrate after a base-rate shift.

### 3.4 Regression metrics

**Definition.** Regression metrics measure the size of errors between predicted and actual numbers: **MAE** averages absolute errors, **MSE** averages squared errors, **RMSE** is MSE's square root in the target's units, **R²** is the share of variance explained relative to predicting the mean, and **MAPE** averages absolute percentage errors.

**Drill-down.**

| Metric | Formula | Units | Outlier sensitivity | Notes |
|---|---|---|---|---|
| MAE | mean \|y − ŷ\| | Target units | Low | Optimal prediction = median |
| MSE | mean (y − ŷ)² | Units² | High | Optimal prediction = mean; differentiable |
| RMSE | √MSE | Target units | High | Most common headline number |
| R² | 1 − SSE/SST | Unitless | High | 1 = perfect; 0 = as good as the mean; can be negative out of sample |
| MAPE | mean \|y − ŷ\|/\|y\| | % | Explodes near y = 0 | Asymmetric; avoid for small/zero actuals |
| sMAPE | mean 2\|y − ŷ\|/(\|y\| + \|ŷ\|) | % | Bounded | Still odd near zero |
| WAPE | Σ\|y − ŷ\|/Σ\|y\| | % | Moderate | Robust business-friendly % |
| MASE | MAE / MAE of naive forecast | Unitless | Moderate | < 1 beats "same as last period" |
| Huber loss | MSE for small errors, MAE for large | — | Medium | Good training loss for fat tails |

- **Which to pick:** MAE when all errors cost proportionally and outliers shouldn't dominate; RMSE when big misses are disproportionately bad; WAPE/MASE for forecasts reported to business; R² for "how much do we explain", never alone.
- **Finance note:** for return prediction R² is tiny (often well under a few percent out of sample) and can still be economically valuable. Also check directional accuracy and rank correlation (information coefficient, IC) for cross-sectional signals.

**Theoretical example.** Revenue forecasts (in $M):
```
Company  Actual  Predicted  Error  |Error|  Error²   |Error|/Actual
A          100      110       10      10      100        10%
B          200      190      −10      10      100         5%
C           50       60       10      10      100        20%
D           10       30       20      20      400       200%   ← small actual
MAE  = 50/4  = 12.5         MSE = 700/4 = 175       RMSE = √175 ≈ 13.2
MAPE = 235%/4 ≈ 58.8%  (dominated by D)      WAPE = 50/360 ≈ 13.9%
R²: mean actual = 90, SST = 10² + 110² + 40² + 80² = 20,200, SSE = 700
    R² = 1 − 700/20,200 ≈ 0.965
```
One small company makes MAPE look terrible while every other metric says the model is decent.

**Analogy.** MAE is "average distance off the bullseye". RMSE is the same but a dart in the wall hurts much more than two slightly-off darts.

**Common traps.** MAPE with near-zero actuals; quoting in-sample R²; comparing RMSE across targets with different scales; R² on a trending time series (looks great because of the trend).

### 3.5 Ranking metrics (briefly)

**Definition.** Ranking metrics evaluate the order of results rather than individual predictions: **Precision@k** and **Recall@k** count relevant items in the top k, **MRR** averages the reciprocal rank of the first relevant result, and **NDCG** rewards placing highly relevant items near the top with a logarithmic position discount.

**Drill-down.**
- *Precision@k:* relevant in top k / k. *Recall@k:* relevant in top k / all relevant. *Hit rate@k:* did at least one relevant item appear?
- *MRR:* good when the user needs one right answer (a search box).
- *MAP:* mean of average precision per query; rewards getting all relevant items high.
- *NDCG@k:* DCG = Σ relᵢ / log₂(i + 1); normalise by the ideal ordering's DCG. Handles graded relevance (0/1/2/3).
- Where they appear in your world: RAG retrieval evaluation, stock-screen ranking, alert prioritisation, recommender systems.

**Theoretical example.** A query "Apple Q3 guidance" returns 3 chunks with relevance [1, 0, 1].
```
Precision@3 = 2/3          MRR = 1/1 = 1.0 (first result relevant)
DCG  = 1/log₂2 + 0/log₂3 + 1/log₂4 = 1 + 0 + 0.5 = 1.5
IDCG (ideal order [1,1,0]) = 1 + 1/log₂3 = 1 + 0.631 = 1.631
NDCG@3 = 1.5/1.631 ≈ 0.92
```
**Analogy.** Grading a librarian not just on whether they found the right books, but on whether the best one was on top of the pile.

### 3.6 Choosing the metric from business cost

**Definition.** The right metric is the one that tracks the business outcome of the decision the model drives. In practice that means writing down the cost (or value) of each confusion-matrix cell, choosing a threshold that minimises expected cost under operational constraints, and using a statistical metric (PR-AUC, recall at k, log loss) as the offline proxy.

**Drill-down.**
- **Steps.**
  1. Name the decision (block a transaction, send a loan to manual review, alert an analyst).
  2. Price each outcome: C_FN, C_FP, value of TP (and TN usually 0).
  3. Add constraints: review capacity, latency, regulatory minimum recall, fairness.
  4. Expected cost(threshold) = C_FN·FN + C_FP·FP. Choose the minimum on validation.
  5. Pick an offline proxy that correlates with it (PR-AUC, recall@capacity, cost directly).
  6. Confirm online with an A/B or shadow test on the real business KPI.
- **Theory:** with calibrated probabilities, the cost-optimal threshold is t* = C_FP / (C_FP + C_FN). If a miss costs 9× a false alarm, t* = 1/10 = 0.1.
- **Common business mappings.**

| Problem | Dominant cost | Metric to lead with |
|---|---|---|
| Card fraud | Missed fraud losses vs review cost and customer friction | Recall at fixed precision / at review capacity; expected cost |
| Credit default (PD model) | Mispriced risk, reserves | Log loss/Brier, calibration, ROC-AUC/Gini, KS statistic |
| Earnings-beat screen | Quality of the top of the list | Precision@k, rank IC |
| News sentiment | Wrong label misleads analysts | Macro-F1 (rare negative class), per-class recall |
| Price-feed anomalies | Bad tick reaching clients vs alert fatigue | Recall on known incidents, alerts/day |
| Revenue forecast | Large misses | RMSE/WAPE, bias (mean error) |

**Theoretical example.** Missed fraud costs $450 on average; a false alarm costs $50 (review time plus friction).
```
t* = 50/(50 + 450) = 0.10 → block when P(fraud) ≥ 10%, which only works if probabilities
are calibrated. If the team can only review 300 alerts/day and t = 0.10 produces 800,
the capacity constraint wins: take the top 300 by score and report recall@300.
```
**Analogy.** A smoke detector's sensitivity is set by comparing the cost of a burnt-down house to the annoyance of an alarm when you burn toast.

**Common traps.** Optimising F1 when the costs are known and very asymmetric; forgetting capacity constraints; using an uncalibrated score in the t* formula; ignoring that the costs themselves change (fraud ring active, holiday season).

### Q&A — Section 3

**Basic**

**Q50. What is a confusion matrix?**
A confusion matrix is a table of predicted versus actual classes, which for binary problems gives four counts: true positives, false positives, false negatives and true negatives. Every classification metric is built from those four numbers. I always look at it directly, because a single summary metric can hide where the errors are.

**Q51. Precision vs recall?**
Precision is the share of predicted positives that are actually positive; recall is the share of actual positives the model catches. Precision answers "when I raise an alert, how often am I right?" and recall answers "of all the fraud, how much did I find?". Lowering the threshold raises recall and usually lowers precision.

**Q52. What is the F1 score and why the harmonic mean?**
F1 is the harmonic mean of precision and recall, 2PR/(P + R). The harmonic mean is dragged down by whichever is smaller, so you can't get a good F1 by maxing one and ignoring the other: precision 1.0 with recall 0.01 gives an F1 of about 0.02. If one matters more, I use Fβ, for example F2 to weight recall higher.

**Q53. What is ROC-AUC?**
ROC-AUC is the area under the curve of true positive rate versus false positive rate across all thresholds, and it equals the probability that a random positive is scored above a random negative. 0.5 is random and 1.0 is perfect ranking. It measures ranking, not calibration and not performance at any particular threshold.

**Q54. ROC-AUC vs PR-AUC: when do you use which?**
I use PR-AUC when positives are rare and false alarms matter, and ROC-AUC when classes are more balanced or I want a prevalence-independent ranking measure. ROC's false positive rate divides by the huge number of negatives, so thousands of false alarms barely move it, while precision exposes them directly. On 0.1% fraud, a 0.97 ROC-AUC can coexist with 90% of alerts being false.

**Q55. What is log loss?**
Log loss is the average negative log-probability the model assigned to the true outcome. It rewards confident correct predictions and heavily punishes confident wrong ones: predicting 1% for something that happens costs 4.6, versus 0.1 for predicting 90%. It's a proper scoring rule, so it measures both ranking and calibration.

**Q56. MAE vs RMSE?**
MAE averages absolute errors and treats all errors proportionally; RMSE squares errors before averaging, so large misses dominate. If a forecast that's off by 20 is more than twice as bad as one off by 10, RMSE fits; if not, MAE is more robust. MAE is minimised by predicting the median, MSE by predicting the mean.

**Q57. What does R² mean, and can it be negative?**
R² is the share of the target's variance the model explains compared with always predicting the mean: 1 − SSE/SST. On new data it can be negative, which means the model is worse than predicting the mean. In return prediction, a small positive out-of-sample R² can still be valuable, so I pair it with rank correlation or a backtest.

**Intermediate**

**Q58. Why is MAPE dangerous?**
MAPE divides by the actual value, so near-zero actuals produce enormous percentage errors that dominate the average, and it's asymmetric between over- and under-forecasting. One small company with actual revenue of 10 and a forecast of 30 contributes 200% on its own. I'd use WAPE, MASE or report MAE alongside it.

**Q59. What is calibration and why does it matter in finance?**
Calibration means predicted probabilities match observed frequencies: of loans scored at 5%, about 5% default. It matters whenever the probability is used as a number, such as expected loss = PD × LGD × EAD, pricing or risk limits. A model can rank well (high AUC) and still be miscalibrated, so I check a reliability diagram and the Brier score, and fix it with Platt scaling or isotonic regression on held-out data.

**Q60. Platt scaling vs isotonic regression?**
Platt scaling fits a two-parameter logistic curve to the model's scores, so it's data-efficient but assumes a sigmoid-shaped distortion; isotonic regression fits a flexible monotonic step function that can fix any monotonic distortion but needs more data and can overfit. With a few thousand calibration rows I'd usually start with Platt; with plenty of data, isotonic. Neural nets often use temperature scaling.

**Q61. Macro vs micro vs weighted averaging for multi-class F1?**
Macro averages per-class scores equally, micro pools all predictions together, and weighted averages per-class scores by class size. For 3-class news sentiment where "negative" is rare but important, macro-F1 exposes poor performance on that class, while micro-F1 mostly reflects the big neutral class. I report per-class numbers alongside any average.

**Q62. How would you derive the optimal threshold from costs?**
With calibrated probabilities, the cost-minimising threshold is C_FP / (C_FP + C_FN): flag when the expected cost of missing exceeds the expected cost of a false alarm. If a miss costs $450 and a false alarm $50, the threshold is 0.10. Then I check operational constraints like review capacity, which often override it.

**Q63. What are ranking metrics like NDCG and MRR used for?**
They evaluate the order of results rather than individual predictions. MRR is the average of one over the rank of the first relevant result, good when one answer is enough; NDCG rewards putting highly relevant items near the top with a log discount and supports graded relevance. I use them for RAG retrieval and for ranking stock screens or alerts.

**Advanced**

**Q64. Can a model have high AUC but poor calibration, or good calibration but low AUC?**
Yes to both. AUC only depends on the order of scores, so squashing all probabilities toward 0.5 keeps AUC but ruins calibration. Conversely, a model that predicts the base rate for everyone is perfectly calibrated on average but has an AUC of 0.5. You need both discrimination and calibration when probabilities drive money decisions.

**Q65. Two fraud models: A has higher ROC-AUC, B has higher PR-AUC. Which do you ship?**
Probably B, if the business operates at the low-false-alarm end where alerts are reviewed. PR-AUC reflects precision where positives are rare, while ROC-AUC differences may come from regions of the curve nobody operates in. I'd settle it by computing the actual business metric, like recall at our daily review capacity or expected cost at our threshold, and checking significance with a bootstrap.

---
## 4. Optimization and deep learning

### 4.1 Loss functions

**Definition.** A **loss function** maps a model's prediction and the true target to a single number measuring how wrong the prediction is; training means adjusting parameters to minimise its average over the data. The loss must match the task (regression, classification, ranking) and be differentiable for gradient-based training.

**Drill-down.**
- **Loss vs cost vs metric.** *Loss:* error on one example. *Cost / objective:* average loss plus any regularization, what the optimiser minimises. *Metric:* what humans judge (F1, PR-AUC), which may not be differentiable. You train on a loss and select on a metric.

| Loss | Formula (one example) | Task | Behaviour |
|---|---|---|---|
| MSE | (y − ŷ)² | Regression | Punishes big errors heavily; predicts the mean |
| MAE (L1) | \|y − ŷ\| | Regression | Robust to outliers; predicts the median |
| Huber | MSE if \|e\| < δ, else linear | Regression | Best of both for fat tails |
| Quantile (pinball) | τ·e if e ≥ 0 else (τ − 1)·e | Regression | Predicts a percentile (risk bands) |
| Binary cross-entropy | −[y ln p + (1 − y) ln(1 − p)] | Binary / multi-label | Proper probabilities |
| Categorical cross-entropy | −ln p(true class) | Multi-class (softmax) | Standard for classification and LLM next-token |
| Hinge | max(0, 1 − y·s) | SVM | Margin-based, no probabilities |
| Focal loss | −(1 − p)^γ ln p | Imbalanced classification | Down-weights easy examples |
| Contrastive / InfoNCE | Pull positives together, push negatives apart | Embeddings | How retrieval embedding models are trained |

**Theoretical example (cross-entropy, 3-class sentiment).** Headline is truly *positive*.
```
Model output (softmax):  positive 0.7, neutral 0.2, negative 0.1
Loss = −ln(0.7) = 0.357
If the model had said positive 0.2 → loss = −ln(0.2) = 1.609
LLM pretraining uses exactly this loss over the vocabulary for every next token.
```
**Analogy.** The loss is the score in golf: lower is better, and the rules of scoring decide what kind of player you train.

**Common traps.** Applying softmax and then a loss that already applies it (PyTorch `CrossEntropyLoss` expects raw logits; `BCEWithLogitsLoss` expects logits too). Optimising MSE on a heavy-tailed target and being dominated by outliers.

### 4.2 Gradient descent and the learning rate

**Definition.** **Gradient descent** is an iterative optimisation algorithm that updates parameters in the direction of the negative gradient of the loss, θ ← θ − η·∇L(θ), where η is the **learning rate** (step size). Variants differ in how much data is used to estimate the gradient per step: all of it (batch), a small subset (mini-batch), or one example (stochastic).

**Drill-down.**
- **Gradient:** the vector of partial derivatives; it points toward steepest *increase*, so we step the opposite way.
- **Variants.**

| Variant | Data per step | Pros | Cons |
|---|---|---|---|
| Batch GD | Entire dataset | Exact gradient, smooth | Slow, memory-heavy for big data |
| Mini-batch GD | e.g. 32–4,096 rows | GPU-efficient, standard | Some noise; batch size is a hyperparameter |
| SGD (pure) | 1 example | Cheap steps, noise helps escape bad regions | Very noisy, slow on hardware |

  (In deep learning "SGD" usually means mini-batch SGD.)
- **Epoch / iteration / batch:** an *iteration* is one parameter update on one batch; an *epoch* is enough iterations to see every training example once.
- **Learning rate.**
  - Too small: slow progress, may stall. Too large: overshoots, oscillates or diverges (loss becomes NaN).
  - *Schedules:* step decay, cosine decay, **warmup** (start small, ramp up; standard for transformers), reduce-on-plateau, one-cycle.
  - *Finding it:* LR range test (increase LR each batch, pick a value just before loss blows up).
- **Batch size interaction:** bigger batches give less noisy gradients and often allow a larger learning rate (roughly linear scaling heuristic), but very large batches can generalise slightly worse without tuning.
- **Convex vs non-convex:** linear/logistic regression losses are convex (one minimum). Neural-net losses are non-convex, but in high dimensions most bad critical points are saddle points rather than poor local minima, and noise plus momentum helps escape them.

**Theoretical example (one step by hand).** Model ŷ = w·x, one data point x = 2, y = 6, start w = 1, loss L = (ŷ − y)².
```
Forward:   ŷ = 1·2 = 2           L = (2 − 6)² = 16
Gradient:  dL/dw = 2(ŷ − y)·x = 2(−4)(2) = −16
Step η = 0.1:  w ← 1 − 0.1·(−16) = 2.6     → ŷ = 5.2, L = 0.64    (big improvement)
Step η = 0.5:  w ← 1 − 0.5·(−16) = 9.0     → ŷ = 18,  L = 144     (overshot: diverging)
Optimum w = 3. The same gradient, two learning rates, opposite outcomes.
```
**Analogy.** Walking downhill in fog: you feel the slope under your feet (gradient) and take a step (learning rate). Tiny steps take forever; giant leaps fly over the valley onto the opposite hillside.

**Common traps.** Not shuffling batches in i.i.d. data (but *do not* shuffle across time in a time-series split; shuffling *within* a training window is fine); forgetting `optimizer.zero_grad()` so gradients accumulate; diagnosing "model doesn't learn" without first trying to overfit one small batch.

### 4.3 Optimizers: momentum, RMSProp, Adam, AdamW

**Definition.** Optimizers are update rules built on gradient descent. **Momentum** accumulates a running average of past gradients to smooth and accelerate updates; **Adam** combines momentum with per-parameter step sizes scaled by a running average of squared gradients; **AdamW** is Adam with weight decay applied directly to the weights rather than added to the gradient, which makes regularization work as intended.

**Drill-down.**
- **Momentum:** v ← βv + g; θ ← θ − ηv (β ≈ 0.9). Like a ball rolling downhill: keeps moving in consistent directions, damps zig-zags.
- **RMSProp:** keeps s ← βs + (1 − β)g², and steps η·g/√(s + ε). Parameters with consistently large gradients get smaller steps.
- **Adam.**
  1. m ← β₁m + (1 − β₁)g (first moment, momentum; β₁ ≈ 0.9)
  2. v ← β₂v + (1 − β₂)g² (second moment; β₂ ≈ 0.999)
  3. Bias correction: m̂ = m/(1 − β₁ᵗ), v̂ = v/(1 − β₂ᵗ) (m and v start at 0, so early estimates are too small)
  4. θ ← θ − η·m̂/(√v̂ + ε)
- **AdamW.** With plain Adam, an L2 term in the loss gets divided by √v̂ like any gradient, so heavily-updated weights are regularized less, which isn't what you wanted. AdamW applies θ ← θ − η·λ·θ separately (decoupled). It's the default for transformers and LLM fine-tuning.
- **Others:** Adagrad (accumulates all past g², step size shrinks forever), Lion, Adafactor (memory-light, used for big models), 8-bit Adam (memory-light for fine-tuning).

| Optimizer | Adapts per-parameter step? | Momentum? | Typical use |
|---|---|---|---|
| SGD | No | No | Simple/convex problems |
| SGD + momentum | No | Yes | CNNs, often generalises well when well tuned |
| RMSProp | Yes | No | RNNs historically |
| Adam | Yes | Yes | Default for most deep learning |
| AdamW | Yes | Yes | Transformers, LLM fine-tuning |

**Theoretical example (Adam's first step).** Gradient g = 4 at step t = 1.
```
m = 0.9·0 + 0.1·4 = 0.4            v = 0.999·0 + 0.001·16 = 0.016
m̂ = 0.4/(1 − 0.9) = 4              v̂ = 0.016/(1 − 0.999) = 16
step = η·4/√16 = η·1               → first step size ≈ η, whatever the gradient's scale.
Without bias correction: η·0.4/√0.016 ≈ η·3.16, a badly scaled first step.
```
**Analogy.** Momentum is a heavy ball that doesn't stop at every small bump. Adam is a hiker with a separate stride length for every direction: short strides where the ground is steep and jumpy, longer ones where it's gentle and consistent.

**Common traps.** Using Adam + L2-in-the-loss and calling it weight decay; reusing a fine-tuning learning rate from pretraining (fine-tuning usually needs much smaller LRs); no warmup for transformers.

### 4.4 Neural networks and backpropagation

**Definition.** A **neural network** is a composition of layers, each computing a linear transformation followed by a non-linear activation, so the whole network can approximate complex functions. **Backpropagation** computes the gradient of the loss with respect to every parameter efficiently by applying the chain rule backward from the output, reusing intermediate results from the forward pass.

**Drill-down.**
- **Parts.** *Neuron:* weighted sum + bias + activation. *Layer:* many neurons in parallel, h = σ(Wx + b). *Depth:* number of layers. *Width:* neurons per layer. *Parameters:* all W and b. *Logits:* the raw final-layer outputs before softmax/sigmoid.
- **Why non-linearity?** Stacking linear layers without activations collapses to one linear layer (W₂W₁x is just another matrix times x).
- **Universal approximation:** a wide enough network with one hidden layer can approximate any continuous function, but depth makes it far more parameter-efficient in practice.
- **Training loop:** forward pass (compute predictions and loss) → backward pass (backprop gradients) → optimiser step → repeat.
- **Backprop mechanics.** Each operation knows its local derivative. The gradient flowing into a node is multiplied by its local derivative and passed back. Cost is roughly 2× the forward pass, which is why deep nets are trainable at all. Frameworks (PyTorch autograd) build the computation graph automatically.
- **Initialisation.** Weights must be random (symmetry breaking) and scaled so activations neither explode nor vanish: Xavier/Glorot for tanh/sigmoid, He/Kaiming for ReLU.

**Theoretical example (backprop by hand).** x = 1 → h = w₁x → a = ReLU(h) → ŷ = w₂a; target y = 5; L = (ŷ − y)²; w₁ = 2, w₂ = 3.
```
Forward:   h = 2,  a = 2,  ŷ = 6,  L = (6 − 5)² = 1
Backward:  dL/dŷ  = 2(ŷ − y)        = 2
           dL/dw₂ = dL/dŷ · a       = 2·2 = 4
           dL/da  = dL/dŷ · w₂      = 2·3 = 6
           dL/dh  = dL/da · ReLU'(h) = 6·1 = 6   (ReLU' = 1 because h > 0)
           dL/dw₁ = dL/dh · x       = 6·1 = 6
Update (η = 0.01): w₂ = 3 − 0.04 = 2.96,  w₁ = 2 − 0.06 = 1.94 → ŷ ≈ 5.74, L ≈ 0.55
If h had been negative, ReLU' = 0 and w₁ would get no gradient ("dead ReLU").
```
**Analogy.** A factory assembly line that produced a faulty product: you trace back from the final inspection, station by station, assigning each station its share of the blame, and each adjusts accordingly.

### 4.5 Activation functions

**Definition.** An **activation function** is the non-linear function applied to a neuron's weighted sum, which lets a network model non-linear relationships. The choice affects gradient flow and training stability; ReLU-family functions are standard in hidden layers, GELU/SiLU in transformers, and sigmoid/softmax at outputs for probabilities.

**Drill-down.**

| Activation | Formula | Range | Derivative behaviour | Where used |
|---|---|---|---|---|
| Sigmoid | 1/(1 + e^(−x)) | (0, 1) | Max 0.25, vanishes at extremes | Binary output, gates in LSTM |
| Tanh | (eˣ − e^(−x))/(eˣ + e^(−x)) | (−1, 1) | Max 1, vanishes at extremes; zero-centred | RNN hidden states |
| ReLU | max(0, x) | [0, ∞) | 1 for x > 0, 0 for x < 0 | Default hidden layers |
| Leaky ReLU | x if x > 0 else 0.01x | (−∞, ∞) | Never fully 0 | Fixes dead ReLUs |
| GELU | x·Φ(x) | ≈(−0.17, ∞) | Smooth | BERT, GPT-style transformers |
| SiLU / Swish | x·σ(x) | ≈(−0.28, ∞) | Smooth | SwiGLU in Llama-style FFNs |
| Softmax | e^(zᵢ)/Σe^(zⱼ) | (0, 1), sums to 1 | — | Multi-class output, attention weights |

**Theoretical example (softmax).** Logits for [positive, neutral, negative] = [2.0, 1.0, 0.1].
```
e^2.0 = 7.39,  e^1.0 = 2.72,  e^0.1 = 1.11     sum = 11.22
probabilities = [0.66, 0.24, 0.10]
Divide logits by temperature T = 2 → [1.0, 0.5, 0.05] → probabilities [0.50, 0.30, 0.19]
(higher temperature = flatter distribution; the same knob as LLM sampling temperature)
```
**Analogy.** Activations are dimmer switches with particular shapes: ReLU is "off below zero, linear above", sigmoid is a switch that saturates fully on or fully off.

**Common traps.** Sigmoid/tanh in deep hidden stacks (vanishing gradients); applying softmax before `CrossEntropyLoss`; a ReLU network where many units have died after a too-large learning rate.

### 4.6 Vanishing and exploding gradients

**Definition.** **Vanishing gradients** occur when gradients shrink exponentially as they're backpropagated through many layers or time steps, so early layers barely learn; **exploding gradients** occur when they grow exponentially and destabilise training. Both arise because backprop multiplies many per-layer derivatives together.

**Drill-down.**
- **Cause.** dL/dw₁ = product of local derivatives across layers. If each factor is < 1, the product → 0; if > 1, → ∞. Recurrent nets suffer most, because the same weight matrix multiplies at every time step.
- **Symptoms.** Vanishing: early-layer weights don't change, loss plateaus. Exploding: loss spikes or turns NaN, huge weight updates.
- **Fixes.**

| Fix | How it helps | Fixes |
|---|---|---|
| ReLU-family activations | Derivative 1 for positive inputs | Vanishing |
| Residual (skip) connections | Gradient has an identity path: d(x + f(x))/dx = 1 + f′ | Vanishing (ResNets, transformers) |
| Normalisation (Batch/Layer/RMSNorm) | Keeps activations in a healthy range | Both |
| Proper init (He/Xavier) | Keeps variance stable layer to layer | Both |
| LSTM/GRU gates | Additive cell-state path through time | Vanishing in RNNs |
| Gradient clipping | Caps the gradient norm (e.g. 1.0) | Exploding |
| Lower learning rate / warmup | Smaller steps early | Exploding |

**Theoretical example.** Sigmoid's derivative is at most 0.25.
```
10 sigmoid layers: gradient factor ≤ 0.25¹⁰ ≈ 0.00000095   → first layer learns ~nothing
Per-layer factor of 1.5 over 20 RNN steps: 1.5²⁰ ≈ 3,325   → explosion
With a residual path, each layer contributes (1 + small), so the product stays near 1.
```
**Analogy.** A game of telephone through 50 people: by the end the message has faded to nothing (vanishing) or been exaggerated beyond recognition (exploding). Residual connections are like also passing the original note down the line.

### 4.7 Batch normalization vs layer normalization

**Definition.** **Batch normalization** normalises each feature using the mean and variance computed across the examples in a mini-batch, then applies a learned scale and shift. **Layer normalization** normalises across the features within each single example, so it doesn't depend on batch size; it's the standard in transformers (often as RMSNorm).

**Drill-down.**
- **Common steps:** subtract mean, divide by standard deviation (+ ε), then multiply by learned γ and add learned β, so the network can undo the normalisation if useful.
- **BatchNorm specifics.** Needs reasonably large batches; behaves differently in training (batch statistics) and inference (running averages), so `model.eval()` matters; awkward with variable-length sequences. Great for CNNs.
- **LayerNorm specifics.** Same computation at train and inference; works with batch size 1 and variable-length sequences. **Pre-LN** (normalise before attention/FFN) trains more stably than post-LN in deep transformers.
- **RMSNorm:** divides by root-mean-square without subtracting the mean; cheaper, works as well; used in Llama-style models.
- **Why normalise at all?** Smoother loss landscape, allows larger learning rates, less sensitivity to initialisation, mild regularization (BatchNorm).

| | BatchNorm | LayerNorm |
|---|---|---|
| Normalises over | Batch dimension, per feature | Feature dimension, per example |
| Depends on batch size | Yes | No |
| Train vs inference | Different (running stats) | Same |
| Typical home | CNNs | Transformers, RNNs |

**Theoretical example.** A batch of 3 examples × 2 features:
```
           f1    f2
ex1         1   100
ex2         2   200
ex3         3   300
BatchNorm (per column): f1 mean 2, std 0.816 → [−1.22, 0, 1.22]; f2 → [−1.22, 0, 1.22]
LayerNorm (per row):    ex1 [1, 100]: mean 50.5, std 49.5 → [−1, 1]
                        ex2 [2, 200] → [−1, 1];  ex3 [3, 300] → [−1, 1]
```
**Analogy.** BatchNorm grades on a curve across the class for each subject. LayerNorm normalises each student's scores across their own subjects.

### 4.8 CNNs, RNNs and LSTMs (briefly)

**Definition.** A **convolutional neural network (CNN)** slides small learned filters across an input to detect local patterns with shared weights. A **recurrent neural network (RNN)** processes a sequence one step at a time, carrying a hidden state that summarises the past. An **LSTM** is an RNN with gates (forget, input, output) and a separate cell state that let it keep information over long sequences.

**Drill-down.**
- **CNN.** *Filter/kernel:* small weight window. *Stride:* step size. *Padding:* border handling. *Pooling:* downsampling (max/average). *Receptive field:* how much input one output sees, growing with depth. Key ideas: locality and weight sharing (translation equivariance). Used for images, and 1-D convolutions for time series and text (fast local pattern detection).
- **RNN.** hₜ = tanh(W_h·hₜ₋₁ + W_x·xₜ + b). Sequential, so it can't parallelise across time; vanishing gradients limit memory to short ranges.
- **LSTM.**
  - *Forget gate fₜ:* what fraction of the old cell state to keep.
  - *Input gate iₜ:* how much of the new candidate to write.
  - *Output gate oₜ:* how much of the cell state to expose as hₜ.
  - Cell update cₜ = fₜ ⊙ cₜ₋₁ + iₜ ⊙ c̃ₜ is **additive**, which gives gradients a near-constant path through time.
- **GRU:** simplified LSTM with update and reset gates; fewer parameters, similar performance.

| | CNN | RNN/LSTM | Transformer |
|---|---|---|---|
| Core op | Local convolution | Step-by-step recurrence | Self-attention over all positions |
| Parallel over sequence | Yes | No | Yes |
| Long-range dependencies | Needs depth | Hard (LSTM helps) | Direct (any token to any token) |
| Cost in length n | O(n) | O(n) sequential | O(n²) attention |
| Finance uses | 1-D patterns in price/volume, chart images | Classic sequence models of returns, older NLP | Modern NLP, LLMs, increasingly time series |

**Theoretical example (1-D convolution).** Prices [100, 102, 101, 105], kernel [−1, 1] (a "difference" detector):
```
positions (100,102) → −100 + 102 = 2
          (102,101) → −102 + 101 = −1
          (101,105) → −101 + 105 = 4        output = [2, −1, 4] = day-over-day changes
A learned kernel can discover detectors like this (or "three up days in a row") by itself.
```
**Analogy.** A CNN is a magnifying glass slid across a page looking for a specific shape. An RNN reads a sentence word by word keeping notes in a notebook; an LSTM has rules for what to erase from the notebook and what to write.

### 4.9 Attention → transformers (the bridge to LLMs)

**Definition.** **Attention** computes each output as a weighted average of value vectors, where the weights come from the similarity between a query and a set of keys. **Self-attention** applies this within one sequence so every token can directly gather information from every other token. The **transformer** is an architecture built from stacked self-attention and feed-forward layers with residual connections and normalisation, replacing recurrence entirely.

**Drill-down.**
- **Why it was invented.** Encoder–decoder RNNs squeezed a whole sentence into one fixed vector (bottleneck) and processed tokens sequentially. Attention (2014–15) let the decoder look back at all encoder states; "Attention Is All You Need" (2017) dropped the RNN altogether.
- **Scaled dot-product attention:** Attention(Q, K, V) = softmax(QKᵀ/√d_k)·V.
  - *Query (Q):* what this token is looking for. *Key (K):* what each token offers. *Value (V):* the information passed along. All three are learned projections of the token embeddings.
  - *√d_k scaling:* keeps dot products from growing with dimension and saturating the softmax.
- **Multi-head attention:** several attention operations in parallel with different projections, so different heads can track different relations (syntax, coreference, numbers).
- **Positional information:** attention itself is order-blind, so positions are added (sinusoidal, learned, or rotary/RoPE in modern LLMs).
- **Masks:** *causal mask* (each token sees only earlier tokens: GPT); *padding mask*.
- **Transformer block:** (LayerNorm →) multi-head self-attention → residual add → (LayerNorm →) feed-forward network (two linear layers with GELU/SwiGLU) → residual add.
- **Three families:** encoder-only (BERT: understanding/classification/embeddings), decoder-only (GPT: generation), encoder–decoder (T5, original transformer: translation/summarisation). See §5.3.
- **Trade-off:** O(n²) compute and memory in sequence length, fixed by efficient kernels (FlashAttention), KV caching at inference, and sparse/linear attention variants. Detailed LLM internals are in file 05.

**Theoretical example (attention by hand).** "Apple beat guidance; it rallied." Compute the output for "it" over two other tokens. d_k = 2.
```
Query("it")       q = [1, 0]
Key("Apple")      k₁ = [1, 0]      Value("Apple")    v₁ = [10, 0]
Key("guidance")   k₂ = [0, 1]      Value("guidance") v₂ = [0, 10]
Scores:   q·k₁/√2 = 0.707,   q·k₂/√2 = 0
Softmax:  e^0.707 = 2.03, e^0 = 1  → weights [0.67, 0.33]
Output:   0.67·[10, 0] + 0.33·[0, 10] = [6.7, 3.3]
"it" now carries mostly Apple's information: that's how coreference gets resolved.
```
**Analogy.** At a conference, each attendee (token) has a question (query), a name badge listing their expertise (key) and their knowledge (value). Everyone listens most to the people whose badges best match their question.

### 4.10 Embeddings

**Definition.** An **embedding** is a learned dense vector representation of a discrete item such as a word, sentence, ticker or customer, placed so that similar items have nearby vectors. It replaces sparse one-hot codes with compact vectors that capture meaning and can be compared with cosine similarity.

**Drill-down.**
- **One-hot vs dense.** One-hot: vocabulary-sized, all words equally distant, no meaning. Dense: e.g. 384–3,072 dimensions, learned so geometry reflects similarity.
- **How they're learned.** As a lookup table (embedding layer) trained with the rest of the network; via word2vec-style context prediction; via contrastive training for sentence embeddings (pull a query and its relevant passage together).
- **Types.** *Static word embeddings* (word2vec, GloVe, one vector per word); *contextual token embeddings* (BERT/GPT hidden states, vary with context); *sentence/document embeddings* (used for RAG, clustering, classification features); *entity embeddings* for categoricals in tabular nets (merchant ID, ticker).
- **Similarity.** Cosine similarity = (a·b)/(‖a‖‖b‖), in [−1, 1]; dot product if vectors are normalised.
- **Uses.** Semantic search/RAG, deduplicating news, clustering topics, features for a downstream classifier, recommendations.

**Theoretical example.** Toy 2-D embeddings:
```
"beat"    = [0.80, 0.60]     "exceed" = [0.70, 0.70]     "miss" = [−0.60, 0.80]
cos(beat, exceed) = (0.56 + 0.42)/(1.00·0.99) ≈ 0.99   → near-synonyms
cos(beat, miss)   = (−0.48 + 0.48)/(1.00·1.00) = 0.00  → unrelated direction
```
**Analogy.** A map where cities that are culturally similar sit near each other, so "distance" means "how alike".

### 4.11 Transfer learning

**Definition.** **Transfer learning** reuses a model pretrained on a large, general task as the starting point for a different, usually smaller task. You either use its learned representations as fixed features or **fine-tune** some or all of its weights on the new data, which needs far less labelled data and compute than training from scratch.

**Drill-down.**
- **Why it works:** early layers learn general features (edges in vision; syntax and word meaning in language); later layers are more task-specific.
- **Strategies.**

| Strategy | What's trained | Data needed | Compute | When |
|---|---|---|---|---|
| Zero-shot (prompting an LLM) | Nothing | 0 labels | Inference only | No labels, changing tasks |
| Feature extraction (frozen) | A small head on top (e.g. logistic regression on embeddings) | Hundreds | Very low | Quick strong baseline |
| Partial fine-tune | Top layers + head | Thousands | Low–medium | Moderate data |
| Full fine-tune | All weights | Thousands+ | Higher | Best accuracy, domain shift |
| PEFT (LoRA, adapters) | Small added matrices | Thousands | Low | Large models, many tasks |
| Domain-adaptive pretraining | Continue MLM/next-token on domain text, then fine-tune | Large unlabelled corpus | High | Strong domain shift (finance jargon): FinBERT's approach |

- **Risks.** *Catastrophic forgetting* (fine-tuning erases general ability; use low LR, fewer epochs, PEFT); *negative transfer* (source domain too different); licence and data-provenance constraints.

**Theoretical example.** You have 3,000 labelled earnings-call sentences (bullish/neutral/bearish).
```
Train from scratch: a transformer needs millions of examples → fails on 3k.
Feature extraction: embed each sentence with a pretrained encoder, train logistic regression
                    → good baseline in minutes.
Fine-tune FinBERT:  start from weights that already "know" finance language, 2–4 epochs,
                    LR around 2e-5 → typically the best of the three for this data size.
```
**Analogy.** A trained accountant learning a new country's tax code learns far faster than someone who has never seen a balance sheet.

### 4.12 A minimal PyTorch training loop

**Definition.** A training loop repeatedly performs a forward pass to compute predictions and loss, a backward pass to compute gradients, and an optimiser step to update the weights, over mini-batches for several epochs, while evaluating on validation data with gradients and dropout turned off.

**Drill-down (the six lines that matter).** `model.train()` → `optimizer.zero_grad()` → `logits = model(x)` → `loss = loss_fn(logits, y)` → `loss.backward()` → `optimizer.step()`. Then `model.eval()` + `torch.no_grad()` for validation, early stopping on validation loss, and save the best checkpoint.

**Code.**
```python
import torch, torch.nn as nn
from torch.utils.data import TensorDataset, DataLoader

torch.manual_seed(0)
X = torch.randn(2000, 20); y = (X[:, 0] + 0.5 * X[:, 1] > 0).float()   # toy "beat" label
train = DataLoader(TensorDataset(X[:1600], y[:1600]), batch_size=64, shuffle=True)
X_va, y_va = X[1600:], y[1600:]

model = nn.Sequential(nn.Linear(20, 64), nn.ReLU(), nn.Dropout(0.2), nn.Linear(64, 1))
loss_fn = nn.BCEWithLogitsLoss()                      # expects raw logits, applies sigmoid itself
opt = torch.optim.AdamW(model.parameters(), lr=1e-3, weight_decay=1e-2)

best, patience, bad = float("inf"), 3, 0
for epoch in range(50):
    model.train()
    for xb, yb in train:
        opt.zero_grad()                               # 1. clear old gradients
        loss = loss_fn(model(xb).squeeze(1), yb)      # 2. forward + loss
        loss.backward()                               # 3. backprop
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)  # optional safety
        opt.step()                                    # 4. update weights
    model.eval()                                      # dropout off
    with torch.no_grad():                             # no graph, less memory
        val = loss_fn(model(X_va).squeeze(1), y_va).item()
    if val < best - 1e-4:
        best, bad = val, 0
        torch.save(model.state_dict(), "best.pt")
    else:
        bad += 1
        if bad >= patience:
            break
print("best val loss", round(best, 4), "stopped at epoch", epoch)
```

**Common traps (Section 4)**
- Forgetting `zero_grad()` (gradients accumulate across batches).
- Forgetting `model.eval()` (dropout and BatchNorm behave as in training) or `torch.no_grad()` (memory blow-up).
- Applying sigmoid/softmax before `BCEWithLogitsLoss`/`CrossEntropyLoss`.
- A learning rate that's too high (NaN loss) or, for fine-tuning, copied from training from scratch.
- Not checking that the model can overfit a tiny batch first: if it can't, there's a bug.
- Shuffling across time for time-series data.

### Q&A — Section 4

**Basic**

**Q66. What is a loss function?**
A loss function measures how wrong a prediction is with a single number, and training adjusts parameters to minimise its average. It must match the task: MSE or MAE for regression, cross-entropy for classification, contrastive losses for embeddings. You train on the loss but choose models on the business metric.

**Q67. What is gradient descent?**
Gradient descent is an iterative method that moves parameters a small step in the direction that most decreases the loss, given by the negative gradient. The step size is the learning rate. For example, with ŷ = w·x, a point x = 2, y = 6 and w = 1, the gradient is −16, so a learning rate of 0.1 moves w to 2.6, much closer to the optimum of 3.

**Q68. Batch vs mini-batch vs stochastic gradient descent?**
Batch gradient descent computes the gradient on the full dataset per step, stochastic uses one example, and mini-batch uses a small batch such as 64 rows. Batch is exact but slow, pure SGD is cheap but very noisy, and mini-batch balances both and uses GPUs efficiently, so it's the default. The noise in mini-batches also helps escape saddle points.

**Q69. What happens if the learning rate is too high or too low?**
Too high and updates overshoot the minimum, so the loss oscillates or diverges, often to NaN; too low and training crawls or stalls. In practice I use a learning-rate schedule with warmup for transformers and try a range test. For fine-tuning a pretrained model, the right learning rate is usually much smaller than for training from scratch.

**Q70. What is backpropagation?**
Backpropagation computes the gradient of the loss with respect to every weight by applying the chain rule backward from the output, layer by layer, reusing values from the forward pass. It costs roughly the same order as a forward pass, which is what makes training deep networks feasible. Frameworks like PyTorch do it automatically with autograd.

**Q71. Why do neural networks need activation functions?**
Because without a non-linearity, any stack of linear layers collapses into a single linear layer, so depth adds nothing. Activations like ReLU or GELU let the network model non-linear relationships and interactions. ReLU is the hidden-layer default; sigmoid and softmax are used at the output to produce probabilities.

**Q72. What is an epoch?**
An epoch is one full pass over the training data. With 10,000 rows and batch size 100, one epoch is 100 parameter updates. You typically train for several epochs and use early stopping on validation loss to choose when to stop.

**Q73. What is an embedding?**
An embedding is a learned dense vector that represents a discrete item, like a word, sentence or ticker, so that similar items are close together. Compared with one-hot codes, they're compact and carry meaning, measured with cosine similarity. RAG retrieval, deduplication and semantic clustering all run on sentence embeddings.

**Intermediate**

**Q74. Adam vs SGD with momentum?**
SGD with momentum uses one global learning rate and a running average of gradients; Adam adds per-parameter step sizes scaled by a running average of squared gradients, plus bias correction. Adam converges faster with less tuning and is the default for transformers; well-tuned SGD with momentum sometimes generalises slightly better on vision tasks. For LLM fine-tuning I use AdamW.

**Q75. What is the difference between Adam and AdamW?**
AdamW decouples weight decay from the gradient update: it shrinks weights directly each step instead of adding an L2 term to the loss. In plain Adam the L2 gradient gets divided by the adaptive denominator, so frequently-updated weights get regularized less than intended. AdamW makes weight decay behave consistently and is the standard for transformers.

**Q76. What causes vanishing gradients and how are they fixed?**
They come from backprop multiplying many per-layer derivatives smaller than one, so gradients shrink exponentially toward early layers; sigmoid's derivative is at most 0.25, so ten sigmoid layers can shrink a gradient by a factor of about a million. Fixes are ReLU-family activations, residual connections, normalisation layers, careful initialisation, and LSTM gating for RNNs. Exploding gradients are the opposite and are handled with gradient clipping and lower learning rates.

**Q77. BatchNorm vs LayerNorm?**
BatchNorm normalises each feature across the examples in a batch; LayerNorm normalises across the features of each single example. BatchNorm depends on batch size and behaves differently at training and inference, which suits CNNs; LayerNorm is batch-independent and works with variable-length sequences, so transformers use it, often as RMSNorm. Both stabilise training and allow larger learning rates.

**Q78. What is dropout and why is it turned off at inference?**
Dropout randomly zeros a fraction of activations during training so the network can't rely on any single unit, acting like training an ensemble of thinned networks. At inference you want the full, deterministic network, so dropout is off; with inverted dropout the surviving activations are scaled during training so no rescaling is needed at inference. Forgetting `model.eval()` leaves it on and makes predictions noisy.

**Q79. RNN vs LSTM vs transformer?**
An RNN processes a sequence step by step with a hidden state, an LSTM adds gates and an additive cell state so it remembers longer, and a transformer uses self-attention so every position can look at every other position in parallel. RNNs and LSTMs are sequential and struggle with very long dependencies; transformers parallelise across the sequence and capture long-range links directly, at a cost quadratic in length. That's why transformers replaced LSTMs in NLP.

**Q80. Explain self-attention in plain words.**
Self-attention lets each token build its representation by taking a weighted average of information from all tokens in the sequence, with weights based on how relevant each one is. Each token produces a query, compares it with every token's key via a scaled dot product, softmaxes those scores into weights, and mixes the values. In "Apple beat guidance; it rallied", the token "it" puts most of its weight on "Apple".

**Q81. Why divide by √d_k in attention?**
Because the dot product of two random d-dimensional vectors has variance proportional to d, so with large d the scores get large and the softmax saturates into near one-hot weights with tiny gradients. Dividing by √d_k keeps the scores at a stable scale regardless of dimension. It's a small detail that keeps training well-behaved.

**Q82. What is transfer learning and why is it so effective?**
Transfer learning starts from a model pretrained on a large general task and adapts it to a new task, either by using its features or fine-tuning its weights. It works because the pretrained layers already encode general structure, like grammar and word meaning, so the new task only needs a small amount of labelled data. Fine-tuning FinBERT on a few thousand labelled sentences beats training any transformer from scratch on that data.

**Advanced**

**Q83. Your training loss becomes NaN after a few hundred steps. What do you check?**
I'd check the learning rate first, then the data and numerics. Typical causes are a too-high learning rate or no warmup, exploding gradients, a log of zero or division by zero in a custom loss, inputs containing NaN or extreme values, and fp16 overflow. I'd lower the LR, add gradient clipping, assert no NaNs in a batch, use the logits-based loss functions, and switch to bf16 if mixed precision overflows.

**Q84. Training loss keeps falling but validation loss started rising at epoch 5. What do you do?**
That's overfitting from epoch 5 on, so I'd use the epoch-5 checkpoint via early stopping and then add regularization. Options include more dropout, weight decay, data augmentation, a smaller model, fewer trainable parameters (freeze layers or use LoRA), or more data. I'd also confirm the validation set comes from the same distribution and isn't simply a very different time period.

**Q85. How would you debug a network that doesn't learn at all?**
I'd first try to overfit a single small batch: if loss can't go near zero on 32 examples, there's a bug rather than a modelling issue. Then I check that labels align with inputs, the loss matches the output (logits vs probabilities), `zero_grad` is called, the learning rate is sane, and gradients actually reach early layers. Finally I compare against a simple baseline like logistic regression to make sure there's signal at all.

---
## 5. NLP before and alongside LLMs

### 5.1 Bag-of-words and TF-IDF

**Definition.** **Bag-of-words** represents a document as a vector of word counts, ignoring word order. **TF-IDF** (term frequency × inverse document frequency) reweights those counts so a word scores high when it's frequent in this document but rare across the corpus, highlighting distinctive words and down-weighting ubiquitous ones.

**Drill-down.**
- **Pipeline.** Tokenise → lowercase/normalise → optionally remove stop-words → build vocabulary → count (TF) → weight by IDF → L2-normalise each document vector.
- **Key terms.**
  - *TF(t, d):* count (or frequency) of term t in document d. Often sublinear: 1 + ln(count).
  - *IDF(t):* ln(N / df(t)), where df = number of documents containing t. scikit-learn's default smooth version: ln((1 + N)/(1 + df)) + 1.
  - *n-grams:* include bigrams like "beats estimates" or "not good" to capture some order and negation.
  - *Sparse matrix:* most entries are zero; stored efficiently.
- **Typical models on top:** logistic regression, linear SVM, Naive Bayes. Fast to train, fast to serve, interpretable (top-weighted words per class).
- **Pros:** cheap, strong baseline, explainable, no GPU. **Limits:** no semantics ("beats" and "exceeds" are unrelated columns), no context ("short" position vs short time), vocabulary mismatch, large sparse vectors. Still used for keyword retrieval (BM25 is its cousin) in hybrid RAG.

**Theoretical example.** Three headlines, plain IDF = ln(N/df), N = 3.
```
D1: "apple beats estimates"
D2: "apple misses estimates"
D3: "oil prices rise"
df: apple 2, estimates 2, beats 1, misses 1, oil 1, prices 1, rise 1
IDF: apple ln(3/2) = 0.41   estimates 0.41   beats ln(3) = 1.10   misses 1.10
TF-IDF(D1): apple 0.41, beats 1.10, estimates 0.41
TF-IDF(D2): apple 0.41, misses 1.10, estimates 0.41
"beats" vs "misses" is what distinguishes D1 from D2, and TF-IDF weights exactly those.
A word in every document ("the") would get IDF ln(3/3) = 0 and vanish.
```
**Analogy.** At a conference where everyone says "synergy", hearing "synergy" tells you nothing; hearing "bankruptcy" tells you a lot. IDF is that intuition.

**Code.**
```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.pipeline import make_pipeline

headlines = ["apple beats estimates", "apple misses estimates", "firm raises guidance",
             "firm cuts guidance", "profit beats forecast", "revenue misses forecast"]
labels = [1, 0, 1, 0, 1, 0]                                  # 1 = positive
clf = make_pipeline(TfidfVectorizer(ngram_range=(1, 2)), LogisticRegression()).fit(headlines, labels)
print(clf.predict_proba(["bank beats forecast", "bank cuts guidance"])[:, 1].round(2))
```

### 5.2 word2vec and static embeddings

**Definition.** **word2vec** learns a dense vector for each word by training a shallow network to predict a word's neighbours from the word (**skip-gram**) or the word from its neighbours (**CBOW**), so words used in similar contexts end up with similar vectors. These are **static embeddings**: one vector per word regardless of the sentence it appears in.

**Drill-down.**
- **Distributional hypothesis:** "you shall know a word by the company it keeps".
- **Skip-gram vs CBOW.** Skip-gram predicts context from centre word; better for rare words. CBOW predicts centre from averaged context; faster.
- **Negative sampling:** instead of a softmax over the whole vocabulary, train to tell real (word, context) pairs from a few random "negative" pairs. Makes training cheap.
- **Relatives.** *GloVe* (factorises global co-occurrence counts), *fastText* (sub-word character n-grams, so it handles unseen words and misspellings and ticker-like tokens better).
- **Vector arithmetic:** king − man + woman ≈ queen, showing that directions encode relations.
- **Static vs contextual.**

| | Static (word2vec, GloVe, fastText) | Contextual (BERT, GPT hidden states) |
|---|---|---|
| Vectors per word | One | One per occurrence, depends on context |
| "Apple" fruit vs company | Same vector | Different vectors |
| Cost | Tiny, CPU | Transformer inference |
| Typical use today | Lightweight features, legacy systems | Almost everything |

**Theoretical example (skip-gram training pairs).** Sentence: "company beats consensus estimates", window = 1.
```
centre "company"   → context: "beats"
centre "beats"     → context: "company", "consensus"
centre "consensus" → context: "beats", "estimates"
centre "estimates" → context: "consensus"
The model learns vectors that make these pairs likely. Across millions of filings,
"beats" and "exceeds" appear around the same words ("consensus", "estimates") and end up close.
The static problem: "short" in "short the stock" and "short meeting" gets one vector.
```
**Analogy.** Guessing what a word means by noticing who it hangs out with at parties.

### 5.3 BERT vs GPT (encoder vs decoder)

**Definition.** **BERT** is an encoder-only transformer pretrained by masked language modelling, so each token sees context on both sides; it's designed for understanding tasks like classification, NER and embeddings. **GPT** is a decoder-only transformer pretrained to predict the next token with a causal mask, so each token only sees what came before; it's designed for generation, and at scale it can perform many tasks from instructions alone.

**Drill-down.**
- **Pretraining objectives.** *BERT:* masked language modelling (MLM: predict ~15% hidden tokens) plus, originally, next-sentence prediction (later shown to be of limited value; RoBERTa dropped it). *GPT:* causal language modelling (predict token t from tokens < t).
- **Attention masks.** *Bidirectional* (BERT) vs *causal* (GPT).
- **How you use them.** BERT: add a small head on the [CLS] token (sequence classification) or on every token (NER), then fine-tune. GPT: prompt it (zero/few-shot) or fine-tune for instruction following.
- **Encoder–decoder (T5, BART):** encoder reads the input bidirectionally, decoder generates output; good for summarisation/translation.
- **Sentence embeddings:** encoder models fine-tuned contrastively (sentence-transformers) produce the vectors used in RAG.

| | BERT (encoder) | GPT (decoder) | T5/BART (encoder–decoder) |
|---|---|---|---|
| Sees | Both directions | Left only | Encoder both / decoder left |
| Pretraining | Masked LM | Next token | Denoising / span corruption |
| Best at | Classification, NER, embeddings | Generation, reasoning, instruction following | Summarisation, translation |
| Typical size in practice | 100M–400M params | 1B to hundreds of B | 60M–11B |
| Cost per prediction | Very low | Higher | Medium |
| Finance example | FinBERT sentiment, ticker NER | Earnings-call Q&A, report drafting | Filing summarisation |

**Theoretical example.** "The bank raised its [MASK] for the year."
```
BERT sees both sides: "raised its ___ for the year" → predicts "guidance"/"forecast".
GPT sees only "The bank raised its" → continues "dividend…" or "guidance…" and keeps going.
For classifying sentiment of the whole sentence, BERT reads it all at once; GPT reads it
left-to-right and answers in text when prompted.
```
**Analogy.** BERT is a proof-reader who sees the whole sentence before judging it. GPT is a writer who composes one word at a time.

### 5.4 Small fine-tuned models vs LLM zero-shot

**Definition.** For classification and extraction you can either **fine-tune a small model** (e.g. FinBERT, ~110M parameters) on labelled data or **prompt a large language model zero-/few-shot** with instructions. The trade-off is labelled-data and setup cost versus per-prediction cost, latency, consistency and flexibility.

**Drill-down.**
- **FinBERT:** BERT further pretrained on financial text and fine-tuned for financial sentiment (positive / negative / neutral), commonly on the Financial PhraseBank dataset. Public checkpoints exist; verify licence and fit for your data.
- **Decision factors.**

| Factor | Fine-tuned small model | LLM zero/few-shot |
|---|---|---|
| Labelled data needed | Thousands (or LLM-generated labels) | None to a handful |
| Time to first version | Days | Hours |
| Cost per prediction | Very low (CPU/GPU you control) | Per-token API price × volume |
| Latency | Milliseconds, batchable | Hundreds of ms to seconds |
| Throughput at millions/day | Easy | Expensive, rate-limited |
| Consistency / determinism | High | Lower; prompt and model-version sensitive |
| Changing label taxonomy | Retrain | Edit the prompt |
| Nuance, long context, reasoning | Limited (512-token window for BERT) | Strong |
| Data residency / control | Fully in-house | Depends on provider (Bedrock, VPC) |
| Explainability | Token attributions | Can explain in text (not guaranteed faithful) |

- **Hybrid patterns (what I'd actually propose).**
  1. **Distillation:** have an LLM label tens of thousands of headlines, have humans audit a sample, fine-tune FinBERT on the labels, serve FinBERT.
  2. **Cascade / routing:** FinBERT handles everything; low-confidence or long/complex items go to the LLM.
  3. **Embeddings + linear head:** sentence embeddings + logistic regression as a cheap middle option.
- **Cost reasoning formula:** daily LLM cost ≈ items/day × (prompt tokens + output tokens) × price per token. Prompt overhead (instructions + few-shot examples) often dwarfs the headline itself. Plug in current provider prices; don't quote them from memory.

**Theoretical example (sizing, illustrative only).** 5 million headlines a day.
```
LLM path:   each call = ~250 prompt tokens (instructions + examples) + ~20 headline
            + ~5 output tokens ≈ 275 tokens → 5M × 275 ≈ 1.4 billion tokens/day.
            Cost = 1.4B × (current price per token). Latency per call: hundreds of ms.
FinBERT:    one GPU instance batching hundreds to thousands of headlines per second
            covers 5M/day (≈ 58 per second on average) with headroom.
Decision:   FinBERT (distilled from LLM labels) as the workhorse; LLM for the ~few %
            that are low-confidence, or for richer extraction ("which guidance metric changed?").
```
**Analogy.** Hiring a top consultant for every routine invoice check versus training a junior clerk once and escalating the odd cases to the consultant.

**Common traps.** Comparing a fine-tuned model to an un-tuned prompt on the LLM's home turf only; not measuring LLM label quality before distilling; ignoring 512-token truncation in BERT; assuming the LLM's stated confidence is calibrated.

### 5.5 NER for tickers and companies

**Definition.** **Named entity recognition (NER)** finds spans of text that refer to entities such as organisations, people, tickers and currencies and labels their type. In finance it's usually paired with **entity linking**, which maps each mention to a unique identifier in a reference database (security master), so "Apple", "AAPL" and "Apple Inc." resolve to the same entity.

**Drill-down.**
- **Formulation:** token classification with **BIO tags**: B-ORG (begins an organisation), I-ORG (inside), O (outside). Variants: BIOES/BILOU.
- **Approaches.**

| Approach | How | Pros | Cons |
|---|---|---|---|
| Dictionary / gazetteer + rules | Match against a list of names and tickers; regex for `$AAPL` | Precise for known entities, fast | Ambiguity ("IT", "ALL", "A" are tickers), misses new names |
| Statistical NER (spaCy) | Pretrained pipeline | Quick start | Generic types, weaker on finance jargon |
| Fine-tuned BERT token classifier | Label a few thousand sentences with BIO | High accuracy, fast inference | Needs labelled data |
| LLM extraction | Prompt for JSON list of entities | Zero-shot, flexible types | Cost, latency, hallucinated entities, span offsets unreliable |

- **Entity linking steps.** (1) *Candidate generation:* look up aliases ("Alphabet", "Google", "GOOGL", "GOOG"). (2) *Disambiguation:* use context (sector words, exchange, co-mentioned people) and popularity priors. (3) *Resolution:* map to the internal entity/security identifier, respecting point-in-time (tickers get reassigned after delistings and renames, e.g. Facebook → Meta changed ticker FB → META).
- **Evaluation:** entity-level precision/recall/F1 with exact span + type match (`seqeval`), plus linking accuracy.

**Theoretical example.**
```
Tokens:  Shares  of  Apple   Inc.   rose  after  Tim    Cook   said  $AAPL     demand ...
Tags:    O       O   B-ORG   I-ORG  O     O      B-PER  I-PER  O     B-TICKER  O
Linking: "Apple Inc." → entity ID for Apple Inc.;  "$AAPL" → same entity's listed security
Ambiguity: "apple prices fell" in a commodities report → O (fruit), not the company.
"ALL" in "ALL shares rose" → maybe Allstate's ticker; context decides.
```
**Analogy.** Highlighting every company name in a newspaper (NER), then writing each one's official registration number in the margin (linking).

### Q&A — Section 5

**Basic**

**Q86. What is TF-IDF?**
TF-IDF weights each word by how often it appears in a document times how rare it is across all documents. Words that appear everywhere, like "the" or "company", get low weight, and distinctive words like "downgrade" get high weight. With a logistic regression on top it's a fast, strong text-classification baseline.

**Q87. Bag-of-words vs word embeddings?**
Bag-of-words represents text as sparse word counts where every word is its own unrelated column; embeddings represent words as dense vectors where similar words are close. So bag-of-words can't tell that "beats" and "exceeds" mean similar things, while embeddings can. Bag-of-words is cheaper and more interpretable; embeddings generalise better.

**Q88. What is word2vec?**
word2vec learns a vector per word by training a shallow network to predict neighbouring words, so words used in similar contexts get similar vectors. Skip-gram predicts context from the word and CBOW predicts the word from its context, usually trained with negative sampling. Its limitation is one vector per word, so "Apple" the fruit and Apple the company look the same.

**Q89. What's the difference between BERT and GPT?**
BERT is an encoder-only transformer pretrained by filling in masked words, so it reads in both directions and is best for understanding tasks like classification, NER and embeddings; GPT is decoder-only, pretrained to predict the next token left to right, and is best for generation. BERT-sized models are cheap to fine-tune and serve; GPT-style LLMs can do many tasks from a prompt. FinBERT for sentiment is the encoder side; an LLM drafting an earnings summary is the decoder side.

**Q90. What is NER?**
Named entity recognition is finding and typing spans of text that name things, like companies, people, tickers and currencies. It's usually framed as tagging each token with BIO labels. In finance, NER alone isn't enough; you also need entity linking to map "Apple", "Apple Inc." and "AAPL" to one identifier.

**Intermediate**

**Q91. What are static vs contextual embeddings?**
Static embeddings give a word the same vector everywhere; contextual embeddings give a different vector for each occurrence depending on the surrounding words. word2vec and GloVe are static; BERT and GPT hidden states are contextual. That's why contextual models handle "short the stock" vs "a short call" correctly.

**Q92. For news sentiment at 5 million headlines a day, would you use FinBERT or an LLM?**
I'd make a fine-tuned small model like FinBERT the workhorse and use an LLM selectively. At that volume an LLM's per-token cost, latency and rate limits add up, while a fine-tuned encoder on one GPU handles it in milliseconds per batch with consistent outputs. I'd use the LLM to generate and audit training labels, and route low-confidence or complex items to it in a cascade.

**Q93. How would you get training data for a financial sentiment model without a labelling budget?**
I'd use weak supervision: have an LLM label a large sample with a carefully written rubric, then have a domain expert audit a few hundred to measure label accuracy and fix the rubric. I'd also use public datasets like Financial PhraseBank as a starting point and active learning to send the most uncertain examples for human review. Then I'd fine-tune a small model on the cleaned labels and evaluate on a human-labelled test set only.

**Q94. What makes ticker NER hard?**
Ambiguity, change over time and variety of surface forms. Many tickers are common words ("IT", "ALL", "A", "NOW"), companies have many aliases, and tickers are reassigned after renames or delistings, so linking must be point-in-time. I'd combine a fine-tuned NER model with a dictionary of aliases and context-based disambiguation, and evaluate with entity-level F1.

**Advanced**

**Q95. Why might a fine-tuned FinBERT beat a much bigger LLM on a narrow sentiment task?**
Because it's been trained on exactly the label definitions and data distribution of the task, while the LLM is guessing what you mean by "negative" from a prompt. Financial sentiment has house conventions, like whether "in line with estimates" is neutral or positive, that a fine-tuned model learns from labels. The LLM may still win on long, nuanced or unusual text, which is why a cascade often works best.

**Q96. How do you evaluate an NER system properly?**
I use entity-level precision, recall and F1, where a prediction counts only if both the span boundaries and the type match exactly, rather than token accuracy, which is inflated by all the "O" tokens. I report per-entity-type scores and, separately, linking accuracy to the right identifier. I also test on recent news, because new company names and tickers appear constantly.

---

## 6. Time series in finance

### 6.1 Stationarity and returns

**Definition.** A time series is **(weakly) stationary** if its mean, variance and autocorrelation structure don't change over time. Asset prices are typically non-stationary (they wander like a random walk), while returns are closer to stationary in mean, which is why models are usually built on returns or other differenced/ratio features rather than price levels.

**Drill-down.**
- **Why it matters.** Models learn relationships from the past and assume they hold in the future; that's only reasonable if the statistical properties are stable. Non-stationary inputs also create **spurious regression**: two unrelated trending series look strongly correlated.
- **Types of non-stationarity.** *Trend* (mean drifts), *unit root / random walk* (shocks are permanent), *changing variance* (volatility clustering: calm periods and turbulent periods), *structural breaks / regime changes* (2008, March 2020).
- **Making series more stationary.** Returns (simple Pₜ/Pₜ₋₁ − 1 or log ln(Pₜ/Pₜ₋₁)), differencing, ratios (P/E instead of price), detrending, volatility scaling (divide returns by rolling volatility), cross-sectional ranking. *Fractional differentiation* is an advanced method to keep some memory while gaining stationarity.
- **Tests.**

| Test | Null hypothesis | Small p-value means |
|---|---|---|
| ADF (Augmented Dickey–Fuller) | Unit root (non-stationary) | Evidence of stationarity |
| KPSS | Stationary | Evidence of non-stationarity |

  Use both: ADF rejects and KPSS doesn't → reasonably confident it's stationary.
- **Log vs simple returns.** Log returns add across time (multi-day log return = sum of daily); simple returns aggregate across assets in a portfolio (weighted sum). For small moves they're nearly equal.

**Theoretical example.** Six closes: 100, 102, 101, 105, 104, 108.
```
Price level:   trending up; mean of first half 101.0, second half 105.7 → mean drifts.
Simple returns: +2.00%, −0.98%, +3.96%, −0.95%, +3.85%   (fluctuate around a level)
Log returns:   +1.98%, −0.99%, +3.88%, −0.96%, +3.77%   sum = 7.70% = ln(108/100)
A model fit on price levels in 2015 (S&P ~2,000) sees inputs it has never encountered
in 2025 (S&P ~5,000+); a model on returns sees familiar ranges.
```
**Analogy.** A dog on a long walk (price) wanders anywhere; the length of each step it takes (return) stays in a familiar range.

### 6.2 Autocorrelation, lag and rolling features

**Definition.** **Autocorrelation** is the correlation of a series with its own past values at a given lag. **Lag features** feed past values (e.g. yesterday's return) to a model, and **rolling features** summarise a trailing window (e.g. 20-day volatility); both must be computed strictly from information available before the prediction time.

**Drill-down.**
- **ACF / PACF.** ACF = correlation at each lag; PACF = correlation at lag k after removing the effect of shorter lags. Used to choose AR/MA orders in ARIMA. Daily stock returns show little autocorrelation; **absolute or squared returns** show strong autocorrelation (volatility clustering), which is why volatility is much more predictable than direction.
- **Common features.** Lags (r₍ₜ₋₁₎, r₍ₜ₋₅₎); rolling mean/std/min/max/z-score; momentum (12-month return skipping the last month); exponentially weighted moving averages (EWMA); calendar (day of week, days to earnings); cross-asset (sector index return, VIX level); event features (days since last guidance change).
- **Alignment rules.**
  - Decide the **prediction timestamp** first (e.g. 9:30 am, before the open).
  - Every feature must be computable with data timestamped before it: `shift(1)` after rolling.
  - Labels look forward: `close.shift(−h) / close − 1`. Keep forward-looking label columns away from feature code.
  - For fundamentals, use availability (filing) timestamps with an as-of join.

**Theoretical example.**
```
Day  Close  ret_t    ret_lag1  vol3 (std of past 3 rets, shift 1)  label: next-day up?
1    100     —        —         —                                   1
2    102    +2.0%     —         —                                   0
3    101    −1.0%    +2.0%      —                                   1
4    105    +4.0%    −1.0%      —                                   0
5    104    −1.0%    +4.0%     std(2.0, −1.0, 4.0) = 2.5%           1
6    108    +3.8%    −1.0%     std(−1.0, 4.0, −1.0) = 2.8%          ?
Row 5's features use only returns through day 4; its label is about day 6.
```
(Sample standard deviation shown, rounded.)

**Code.**
```python
import pandas as pd
px = pd.Series([100, 102, 101, 105, 104, 108], index=pd.RangeIndex(1, 7, name="day"))
df = pd.DataFrame({"close": px})
df["ret"] = df["close"].pct_change()
df["ret_lag1"] = df["ret"].shift(1)
df["vol3"] = df["ret"].rolling(3).std().shift(1)          # past-only volatility
df["label_up_next"] = (df["close"].shift(-1) > df["close"]).astype("Int64")
df.loc[df["close"].shift(-1).isna(), "label_up_next"] = pd.NA   # no label on last day
print(df.round(4))
```

### 6.3 Walk-forward validation, purging and embargo

**Definition.** **Walk-forward validation** evaluates a time-series model by repeatedly training on data up to a point in time, testing on the following period, then rolling the cut-off forward, so every test prediction is made only with past data. **Purging** removes training samples whose label windows overlap the test period, and an **embargo** (gap) adds a buffer after the test period (or before it) to prevent leakage through autocorrelation.

**Drill-down.**
- **Expanding vs rolling window.**

| | Expanding window | Rolling (sliding) window |
|---|---|---|
| Training data | All history up to the cut-off | Only the most recent N periods |
| Pros | Uses all data, stable | Adapts to regime change |
| Cons | Old regimes may dominate | Less data, noisier |
| Use when | Relationships are stable | Markets/behaviour shift |

- **Refit frequency:** retrain at each step (realistic but expensive) or every k steps; mimic what production will do.
- **Purging.** If the label is a 5-day forward return, the label on training day t uses prices up to t+5. Any training rows within 5 days before the test start "see" test-period prices: drop them.
- **Embargo.** Also drop a small window after each test block before using data for training (relevant when training data can come after the test block, as in purged k-fold CV).
- **Combinatorial purged CV (CPCV):** generates many train/test path combinations with purging and embargo, to get a distribution of backtest results rather than one path (López de Prado's work).
- **In scikit-learn:** `TimeSeriesSplit(n_splits, test_size, gap, max_train_size)`; `gap` implements a simple purge, `max_train_size` gives a rolling window.

**Theoretical example.**
```
Expanding walk-forward, monthly test blocks, 5-day label horizon, gap = 5 days:
Split 1: train Jan–Jun   [purge last 5 days of Jun]   test Jul
Split 2: train Jan–Jul   [purge last 5 days of Jul]   test Aug
Split 3: train Jan–Aug   [purge last 5 days of Aug]   test Sep

Timeline:
|==========train==========|xxxxx|---test---|
                           ^ purged: these rows' labels look into the test window

Rolling window (6 months):
Split 1: train Jan–Jun → test Jul
Split 2: train Feb–Jul → test Aug
Split 3: train Mar–Aug → test Sep
```
**Analogy.** A trader paper-trading their strategy day by day, only ever using that morning's newspaper, never tomorrow's.

### 6.4 Why random splits are wrong for financial time series

**Definition.** Random (shuffled) splits are wrong for time series because they put future observations in the training set and highly similar adjacent observations on both sides of the split, so the model is evaluated on data it has effectively already seen. The result is an optimistic estimate that doesn't reflect how the model will perform going forward.

**Drill-down (four separate leaks).**
1. **Training on the future:** the model learns from 2023 to predict 2021, absorbing knowledge of what regimes came next.
2. **Near-duplicate neighbours:** a 20-day rolling feature on day t and day t+1 share 19 of 20 inputs; one goes to train, its near-twin to test.
3. **Overlapping labels:** multi-day forward returns overlap between adjacent rows.
4. **Cross-sectional contamination:** in a panel (many stocks × many dates), a random split puts Apple on 5 March in train and Microsoft on 5 March in test; both reflect the same market-wide move that day. Split **by date**, not by row.
- Plus a non-statistical problem: it doesn't simulate the real decision process, so you can't estimate turnover, latency or retraining effects.

**Theoretical example.**
```
Rows (day: feature = 20-day vol, label = next-day up?)
day 100: vol 1.21%, label 1      → random split → TRAIN
day 101: vol 1.22%, label 1      → random split → TEST   (nearly identical to day 100)
day 102: vol 1.22%, label 0      → TRAIN
A k-NN or deep tree "predicts" day 101 by recalling day 100. Validation accuracy looks great;
walk-forward accuracy, where neighbours are never split, drops toward chance.
```
**Analogy.** Studying for an exam by reading half of the actual answer sheet, chosen at random. You'll ace the other half because the questions are nearly identical.

### 6.5 Model families for financial time series

**Definition.** Time-series models range from simple baselines (naive, moving average) through classical statistical models (ARIMA, exponential smoothing, GARCH for volatility) to machine-learning models on engineered lag features (gradient boosting) and deep sequence models (LSTM, temporal CNN, transformers). The right choice depends on data size, horizon, need for uncertainty estimates, and whether you're forecasting level, direction or volatility.

**Drill-down.**

| Family | Idea | Good for | Limits |
|---|---|---|---|
| Naive / random walk ("tomorrow = today") | Baseline | Prices; surprisingly hard to beat | No signal by design |
| Seasonal naive, moving average, EWMA | Simple smoothing | Volumes, seasonal series | No covariates |
| ARIMA / SARIMA | Autoregression + differencing + moving-average errors | Single, stationary-after-differencing series | Linear, one series at a time |
| Exponential smoothing (ETS, Holt-Winters) | Weighted recent history + trend + season | Business forecasts (revenue) | Few covariates |
| GARCH | Variance depends on past shocks and past variance | Volatility forecasting, risk (VaR) | Not for returns' direction |
| GBM on lag/rolling features | Tabular ML with time features | Cross-sectional stock signals, many covariates | Feature engineering burden; no extrapolation |
| LSTM / TCN / transformer forecasters | Learn sequence patterns | Large, rich datasets, many related series | Data-hungry, easy to overfit noisy returns |
| Pretrained time-series foundation models | Zero-shot forecasting from large pretraining | Quick baselines on many series | Unproven on low-signal financial returns |

- **Always beat a baseline:** report improvement over random walk / historical mean, and test economically (after transaction costs) when the output drives trading.
- **Backtest overfitting:** testing hundreds of variants on one history will find a "winner" by chance. Limit trials, keep a final untouched period, track how many configurations you tried, and prefer simpler models.

**Theoretical example (GARCH intuition).**
```
σ²ₜ = ω + α·ε²ₜ₋₁ + β·σ²ₜ₋₁
Yesterday's surprise was big (ε²ₜ₋₁ large) → today's forecast variance rises;
β close to 1 → high volatility persists for a while. That's volatility clustering, the
pattern in absolute returns that direction models can't see.
```
**Analogy.** Forecasting weather: "tomorrow like today" is a strong baseline; a fancy model has to beat it to earn its keep.

**Common traps (Section 6)**
- Shuffled k-fold on time-ordered data; row-level random splits on panels.
- Rolling features that include the current row; backward-fill; labels computed with `shift(-h)` leaking into features.
- Ignoring the gap/purge for multi-day labels.
- Modelling price levels with tree models (no extrapolation).
- Declaring victory without comparing to a random-walk baseline and without transaction costs.
- Tuning on the final holdout period.

### Q&A — Section 6

**Basic**

**Q97. What is stationarity and why does it matter?**
A stationary series has a constant mean, variance and autocorrelation over time. It matters because models assume the relationships learned from the past continue into the future, which only makes sense if the statistics are stable, and because regressing non-stationary series on each other produces spurious correlations. That's why I model returns or ratios rather than raw prices.

**Q98. Why do we model returns instead of prices?**
Because prices are non-stationary, they drift and their scale changes over time, while returns fluctuate around a fairly stable level and are comparable across stocks and periods. A model trained on price levels sees inputs in production it never saw in training. Tree models in particular can't extrapolate to new price levels, but returns stay in a familiar range.

**Q99. What is walk-forward validation?**
Walk-forward validation trains on data up to a cut-off date, tests on the next period, then moves the cut-off forward and repeats, so every prediction only uses the past. It can use an expanding window (all history) or a rolling window (only recent data). It's the time-series replacement for k-fold and mirrors how the model is retrained in production.

**Q100. Why can't you use a random train/test split for stock data?**
Because it trains on the future and puts nearly identical neighbouring days on both sides, so the model effectively memorises the test set. Rolling features on adjacent days share most of their inputs, multi-day labels overlap, and in a panel all stocks on the same day share the market move. I split by time, with a gap, and by date for cross-sectional data.

**Intermediate**

**Q101. What are purging and embargo?**
Purging removes training samples whose label windows overlap the test period, and an embargo adds a buffer of time around the test period that isn't used for training. If the label is a 5-day forward return, training rows in the 5 days before the test block already "see" test-period prices, so they're dropped. In scikit-learn, `TimeSeriesSplit(gap=5)` does a simple version.

**Q102. Expanding vs rolling window: which would you choose?**
Expanding windows use all history and are more stable; rolling windows use only recent data and adapt faster to regime change. For credit models where relationships are fairly stable I'd lean expanding; for short-horizon market signals where behaviour shifts, rolling. I'd test both in the walk-forward backtest and pick based on out-of-sample stability, not one lucky period.

**Q103. What's the difference between the ADF and KPSS tests?**
ADF's null hypothesis is that the series has a unit root, so a small p-value suggests stationarity; KPSS's null is that the series is stationary, so a small p-value suggests non-stationarity. Because their nulls are opposite, using both gives a more confident answer. Prices typically fail ADF; returns typically pass.

**Q104. Why is volatility more predictable than returns?**
Because absolute and squared returns are strongly autocorrelated, big moves cluster with big moves, while the direction of returns has very little autocorrelation. GARCH models exploit exactly that: today's variance depends on yesterday's shock and yesterday's variance. So risk models can be useful even when direction models are close to chance.

**Advanced**

**Q105. How do you avoid backtest overfitting?**
By limiting and recording how many variants I test, keeping a final untouched period, and preferring simple, economically motivated features. Every additional configuration tested on the same history raises the chance of a false winner, so I'd report the number of trials and use stricter significance thresholds or a deflated Sharpe-style adjustment. I'd also check stability across sub-periods and include realistic transaction costs.

**Q106. Your earnings-beat model uses consensus estimates. How do you make it point-in-time correct?**
I'd use the consensus as it stood at the prediction time, from a point-in-time estimates history, not the final consensus just before the announcement or a later revised figure. Every feature gets an as-of timestamp, and the join takes the latest value known before the prediction moment. I'd also handle companies that delisted, and use the originally reported actuals for labels, not restated ones.

---
## 7. MLOps

### 7.1 The ML lifecycle

**Definition.** **MLOps** is the set of practices and tooling for taking ML models from experiment to reliable production and keeping them healthy: versioned data and code, tracked experiments, automated training pipelines, a model registry with approvals, repeatable deployment, and monitoring that triggers retraining. It is DevOps plus the extra moving parts ML has: data, models and their drift.

**Drill-down.**
```
 data sources → validation → feature pipeline → training → evaluation → registry
      ↑                                                             │ (approve)
      │                                                             ▼
 retrain trigger ← monitoring (data drift, performance) ← serving (batch / real-time)
```
- **What makes ML different from normal software:** behaviour is defined by data as much as code; failures are silent (the model still returns a number); quality decays as the world changes; reproducibility requires versioning data, code, config and environment together.
- **Maturity levels (common framing):** level 0 = manual notebooks and hand deployment; level 1 = automated training pipeline with continuous training; level 2 = CI/CD for the pipeline itself plus automated testing, registry and monitoring.

**Analogy.** A restaurant: the recipe (code), the ingredients (data), the kitchen procedures (pipeline), health inspections (monitoring), and a system for updating the menu when tastes change (retraining).

### 7.2 Experiment tracking and reproducibility

**Definition.** **Experiment tracking** records, for every training run, the parameters, metrics, code version, data version, environment and output artifacts, so results can be compared and reproduced. **Reproducibility** means anyone can regenerate the same model (or a statistically equivalent one) from those records.

**Drill-down.**
- **What to log per run.** Git commit; data snapshot ID or hash (S3 version, DVC, table snapshot); feature list; hyperparameters; random seeds; library versions / container image; metrics per fold and on holdout; plots (PR curve, calibration); the model artifact; who ran it and why.
- **MLflow components.** *Tracking* (runs, params, metrics, artifacts), *Models* (a standard packaging format with "flavors" like sklearn, pytorch, pyfunc), *Model Registry* (versions, aliases, tags), *Projects* (reproducible run spec). It also has LLM-evaluation and tracing features in recent versions. Alternatives: Weights & Biases, SageMaker Experiments, Neptune.
- **Sources of non-reproducibility.** Unseeded randomness; non-deterministic GPU kernels; data that changed underneath ("latest" table); unpinned dependencies; different hardware; data order.

**Theoretical example.**
```
Run   commit   data_snapshot   model      lr     num_leaves   PR-AUC (CV mean ± sd)
r41   a1b2c3   fraud_2026_10   LightGBM   0.05   31           0.412 ± 0.018
r42   a1b2c3   fraud_2026_10   LightGBM   0.03   63           0.425 ± 0.021
r43   d4e5f6   fraud_2026_11   LightGBM   0.03   63           0.431 ± 0.019
Question: is r43 better because of the code change or the new data? Only answerable
because both commit and data snapshot are logged.
```
**Code.**
```python
import mlflow
mlflow.set_experiment("fraud-lgbm")
with mlflow.start_run(run_name="lr0.03_leaves63"):
    mlflow.log_params({"lr": 0.03, "num_leaves": 63, "data_snapshot": "fraud_2026_11"})
    mlflow.log_metric("pr_auc_cv_mean", 0.431)          # values from your CV loop
    # mlflow.lightgbm.log_model(model, name="model")    # or artifact_path= in older versions
```

### 7.3 Model registry

**Definition.** A **model registry** is a versioned catalogue of trained models with their lineage (which run, data and code produced them), metadata, and lifecycle state, used to control which version is approved for which environment and to roll back quickly.

**Drill-down.**
- **Key concepts.** *Registered model* (a name, e.g. `credit-pd`); *version* (immutable, v1, v2…); *aliases/stages* (`@champion`, `@challenger`; older MLflow used Staging/Production stages, which newer versions replace with aliases and tags); *approval status* (SageMaker Model Registry: PendingManualApproval / Approved / Rejected); *model card / documentation* (intended use, training data, metrics, limitations: important for model-risk governance in finance, e.g. SR 11-7 in US banking).
- **Flow.** Training pipeline registers a new version → automated checks (metrics vs champion, bias, calibration) → human approval → deployment pipeline promotes it → old version kept for rollback.

**Theoretical example.**
```
credit-pd  v7  @champion   PR-AUC 0.41  approved 2026-08-01   serving prod
credit-pd  v8  @challenger PR-AUC 0.43  shadow-testing since 2026-11-02
→ after 3 weeks of shadow results and sign-off, move @champion to v8; keep v7 for rollback.
```
**Analogy.** A pharmacy's controlled inventory: each batch numbered, traceable to where it was made, and only approved batches leave the shelf.

### 7.4 Feature stores

**Definition.** A **feature store** is a system that defines, computes, stores and serves ML features consistently for both training and inference: an **offline store** holds historical feature values for building training sets with point-in-time correctness, and an **online store** serves the latest values at low latency for real-time predictions.

**Drill-down.**
- **Problems it solves.**
  - *Training–serving skew:* a feature computed one way in a batch SQL job and another way in the API code.
  - *Point-in-time correctness:* building training rows with feature values as they were at each label's timestamp (prevents look-ahead).
  - *Reuse and discovery:* one definition of "30-day transaction count" shared by fraud and credit teams.
- **Point-in-time (as-of) join:** for each (entity, event time), take the most recent feature value with timestamp ≤ event time (minus any availability lag).
- **Tools:** SageMaker Feature Store, Feast, Databricks, Tecton. For batch-only use cases, a well-governed table with as-of joins can be enough.

| | Offline store | Online store |
|---|---|---|
| Purpose | Training sets, batch scoring | Real-time inference |
| Data | Full history with timestamps | Latest value per entity |
| Latency | Seconds–minutes (queries) | Milliseconds (key lookup) |
| Typical tech | S3/Parquet, warehouse | DynamoDB/Redis-style KV store |

**Theoretical example (point-in-time join).**
```
Feature table (customer C1, txn_count_30d):
  valid_from 2026-03-01: 12
  valid_from 2026-03-10: 25
  valid_from 2026-03-20: 40
Label events:
  C1, event 2026-03-15 → correct join takes 25 (latest ≤ 03-15)
  A naive "latest value" join would give 40, a number from 5 days in the future.
```
**Code (as-of join).**
```python
import pandas as pd
feats = pd.DataFrame({"cust": ["C1"]*3, "ts": pd.to_datetime(["2026-03-01", "2026-03-10", "2026-03-20"]),
                      "txn_count_30d": [12, 25, 40]})
events = pd.DataFrame({"cust": ["C1"], "ts": pd.to_datetime(["2026-03-15"]), "label": [1]})
print(pd.merge_asof(events.sort_values("ts"), feats.sort_values("ts"), on="ts", by="cust"))
```
**Analogy.** A shared, labelled pantry: every chef uses the same pre-measured ingredients, and you can see exactly what was in the pantry on any past date.

### 7.5 Serving patterns

**Definition.** **Model serving** is making a trained model's predictions available to consumers, either in **batch** (scoring many records on a schedule and writing results to storage) or **online/real-time** (responding to individual requests synchronously at low latency), with streaming and asynchronous patterns in between.

**Drill-down.**

| Pattern | Latency | Example | AWS option |
|---|---|---|---|
| Batch | Minutes–hours | Nightly credit-risk scores for all accounts; daily sentiment over yesterday's news | SageMaker Batch Transform, Processing jobs, EMR/Glue |
| Real-time synchronous | Milliseconds | Card authorisation fraud score | SageMaker real-time endpoint, container on ECS/EKS, Lambda for small models |
| Serverless | Ms–s with cold starts | Spiky, low-volume internal tools | SageMaker Serverless Inference, Lambda |
| Asynchronous | Seconds–minutes | Large documents, long inference (filing parsing) | SageMaker Asynchronous Inference |
| Streaming | Sub-second continuous | Price-feed anomaly detection on a Kinesis/Kafka stream | Kinesis + Lambda/Flink + endpoint |
| Embedded / edge | Microseconds | Model compiled into the app | ONNX in-process |

- **Concerns.** Latency budget (p50/p99); throughput and autoscaling; model and feature versioning in each response; input validation (schema, ranges); fallbacks (rule-based or last-good model if the model or feature store is down); cost (GPU vs CPU, batching, multi-model endpoints); logging inputs/outputs for monitoring and audit.
- **Optimisation:** ONNX/TorchScript export, quantisation, dynamic batching, caching frequent requests.

**Analogy.** Batch is a bakery baking tomorrow's bread overnight; real-time is a barista making each coffee to order.

### 7.6 Drift and monitoring (PSI, KS test)

**Definition.** **Model monitoring** tracks a deployed model's inputs, outputs and (when labels arrive) performance to catch degradation. **Data drift** (covariate shift) is a change in the input distribution P(X); **concept drift** is a change in the relationship P(y | X), so the same inputs now mean something different; **prior (label) shift** is a change in the class balance P(y).

**Drill-down.**
- **Types of drift.**

| Drift | What changes | Finance example | Detect with |
|---|---|---|---|
| Data / covariate drift | P(X) | New customer segment, a feed starts reporting in thousands instead of units | PSI, KS, chi-square on features |
| Concept drift | P(y \| X) | Fraudsters change tactics; rate hikes change what "high DTI" means for default | Performance on fresh labels, error trends |
| Prior / label shift | P(y) | Default rate doubles in a recession | Predicted positive rate, label rate |
| Prediction drift | Distribution of model outputs | Score distribution shifts upward | PSI on scores |
| Upstream data issues | Pipeline breaks | Nulls jump, a column becomes constant, unit change | Data-quality checks (schema, null %, ranges) |

  Concept drift can be **sudden** (COVID-19, March 2020), **gradual**, **recurring/seasonal**, or **incremental**.
- **Label delay.** Fraud labels (chargebacks) can take weeks, default labels months, so input and prediction drift are early-warning proxies.
- **PSI (Population Stability Index).** Bin the reference (training) distribution, typically into deciles; compute PSI = Σ (actual% − expected%) × ln(actual% / expected%). Common rule of thumb: < 0.1 stable, 0.1–0.25 moderate shift (investigate), > 0.25 significant shift. Originated in credit scoring.
- **KS test (two-sample Kolmogorov–Smirnov).** Statistic D = maximum vertical distance between two empirical CDFs; a p-value tests whether they come from the same distribution. Works for continuous features without binning. With huge samples, tiny irrelevant differences become "significant", so look at D (effect size) too.
- **Others.** Chi-square test (categoricals), Jensen–Shannon divergence, Wasserstein distance, a "domain classifier" (train a model to tell training rows from production rows; AUC far above 0.5 means drift, and its feature importances tell you where).
- **What to alert on:** combine statistical drift with business impact (feature importance × drift), data-quality checks, and performance once labels arrive. Too many drift alerts = alert fatigue.

**Theoretical example (PSI by hand).** A feature (debt-to-income) binned into three groups:
```
Bin         Expected (train)   Actual (this month)   (A − E)    ln(A/E)    term
Low             0.50               0.30               −0.20     −0.511     0.102
Medium          0.30               0.40               +0.10     +0.288     0.029
High            0.20               0.30               +0.10     +0.405     0.041
PSI = 0.102 + 0.029 + 0.041 = 0.172   → moderate shift: investigate.
```
**Theoretical example (KS by hand).** Training sample [1, 2, 3, 4, 5], production sample [3, 4, 5, 6, 7].
```
x:          1    2    3    4    5    6    7
F_train:   0.2  0.4  0.6  0.8  1.0  1.0  1.0
F_prod:    0.0  0.0  0.2  0.4  0.6  0.8  1.0
|gap|:     0.2  0.4  0.4  0.4  0.4  0.2  0.0     → D = 0.4
(With only 5 points each this isn't statistically significant; with 50,000 each it would be.)
```
**Analogy.** Data drift is your customers changing; concept drift is the same customers now wanting different things.

**Code.**
```python
import numpy as np
from scipy.stats import ks_2samp

def psi(expected, actual, bins=10):
    edges = np.quantile(expected, np.linspace(0, 1, bins + 1))
    edges[0], edges[-1] = -np.inf, np.inf
    e = np.histogram(expected, edges)[0] / len(expected)
    a = np.histogram(actual, edges)[0] / len(actual)
    e, a = np.clip(e, 1e-6, None), np.clip(a, 1e-6, None)       # avoid log(0)
    return float(np.sum((a - e) * np.log(a / e)))

rng = np.random.default_rng(0)
train, prod = rng.normal(0.35, 0.10, 50_000), rng.normal(0.40, 0.12, 50_000)
print("PSI", round(psi(train, prod), 3), "KS", ks_2samp(train, prod))
```

### 7.7 Retraining triggers

**Definition.** A **retraining trigger** is the rule that decides when to retrain a model: on a **schedule**, when **monitored drift** exceeds a threshold, when **measured performance** drops, or when an **event** (new data source, regime change, regulation) occurs. Retraining should run through the same automated, evaluated pipeline as the original model, with champion–challenger comparison before promotion.

**Drill-down.**

| Trigger | Pros | Cons | Fits |
|---|---|---|---|
| Scheduled (weekly/monthly) | Simple, predictable | May be too late or wasteful | Stable domains, batch models |
| Data-drift threshold (PSI > 0.25 on key features) | Early warning before labels arrive | Drift isn't always harmful | Long label delays (credit) |
| Performance threshold (PR-AUC drops x% on fresh labels) | Directly tied to quality | Needs labels; lags | Fraud with chargeback feedback |
| Event-driven | Responds to known shocks | Needs human judgement | Rate shocks, new product launch |
| Online / continual learning | Adapts fastest | Risk of learning from poisoned or bad data; hard to govern | Rarely in regulated finance |

- **Guardrails.** Retrain on a correct, point-in-time window; compare the new model against the champion on the same recent holdout; check calibration and fairness; require approval for regulated models; keep rollback.
- **Don't retrain blindly:** if drift came from a broken upstream feed, retraining learns the bug. Diagnose first.

**Theoretical example.**
```
Week 1–6: PSI on score distribution 0.03–0.06 (stable)
Week 7:   PSI jumps to 0.31; null rate in "merchant_country" goes from 0.1% to 18%
Diagnosis: upstream schema change, not a real-world shift → fix the pipeline, don't retrain.
Week 12:  PSI 0.18 on transaction amount, recall on fresh labels down from [your number] to
          [your number] → genuine shift: retrain on the last N months, champion/challenger, promote.
```

### 7.8 A/B testing, shadow deployment, canary, champion–challenger

**Definition.** These are ways to validate a new model on live traffic before full rollout. **Shadow deployment** runs the new model on real requests without using its output; a **canary** sends a small share of traffic to it first; an **A/B test** randomly splits traffic and compares a business metric with statistical rigour; **champion–challenger** is the ongoing practice of comparing a candidate against the production model.

**Drill-down.**

| Method | Users affected | Measures | Use when |
|---|---|---|---|
| Offline backtest | None | Historical metrics | Always first |
| Shadow | None | Latency, errors, prediction agreement, offline metrics on live data | Safety check; also when outcomes can't be randomised |
| Canary (1–5%) | Few | Errors, latency, guardrail metrics | Operational safety of rollout |
| A/B test | Random split (e.g. 50/50) | Causal effect on business KPI | You need to prove business impact |
| Multi-armed bandit | Adaptive | Maximise reward during the test | Many variants, cost of showing the worse one is high |
| Interleaving | Same users see mixed results | Ranking preference | Search / ranking models (more sensitive than A/B) |

- **A/B essentials.** Randomise at the right unit (customer, not request, if outcomes are per customer); fix sample size and duration in advance (§8.7); define one primary metric plus guardrails (latency, complaint rate); avoid peeking and stopping early; watch for novelty effects and interference between groups.
- **Fraud/credit caveat:** you often can't let fraud through just to measure; use shadow mode plus a small, controlled holdout or counterfactual evaluation, and consult risk/compliance.

**Theoretical example.**
```
New fraud model v8 vs champion v7:
1. Shadow 2 weeks: v8 flags 4% more transactions; on cases with labels, v8 catches more
   confirmed fraud at the same alert volume; p99 latency 38 ms vs budget 50 ms.
2. Canary 5% traffic for 3 days: no errors, latency fine.
3. A/B 50/50 by customer for 4 weeks: primary metric = fraud loss per 1,000 transactions;
   guardrail = false-decline rate.
(Numbers above are illustrative; use your own.)
```
**Analogy.** Shadow is a new pilot flying a simulator alongside the real flight; canary is letting them fly one short route; A/B is comparing two pilots' records on randomly assigned routes.

### 7.9 SageMaker Pipelines (briefly)

**Definition.** **Amazon SageMaker Pipelines** is a managed workflow service for defining ML workflows as directed acyclic graphs of steps (processing, training, tuning, evaluation, condition checks, model registration, batch transform), versioned and run reproducibly, integrated with the SageMaker Model Registry and Model Monitor.

**Drill-down.**
- **Typical steps:** ProcessingStep (data prep, feature engineering, evaluation), TrainingStep, TuningStep, ConditionStep (e.g. only register if PR-AUC ≥ threshold), ModelStep / RegisterModel (to the Model Registry with approval status), TransformStep (batch inference), plus quality/bias check steps (Clarify) and Lambda/callback steps.
- **Around it:** Model Registry (versions, approval), endpoints (real-time, serverless, async, batch transform), Model Monitor (data quality, model quality, bias drift, feature-attribution drift), Feature Store, Experiments. CI/CD via SageMaker Projects or your own CodePipeline/GitHub Actions; infrastructure as code with CDK/Terraform.
- **Alternatives:** Step Functions + SageMaker jobs, Airflow (MWAA), Kubeflow, MLflow + your own orchestration.

```
[Process data] → [Train] → [Evaluate] → <PR-AUC ≥ champion?> ─yes→ [Register (Pending)] → human approve → deploy
                                                      └─no→ [Fail + notify]
```

**Common traps (Section 7)**
- Logging metrics but not the data version.
- Computing features differently in training and serving (skew).
- A naive "latest value" join for training data.
- Monitoring only infrastructure (CPU, latency) and not data/prediction quality.
- Alerting on every statistically significant drift with huge samples.
- Retraining automatically on data that was broken upstream.
- A/B tests stopped early because the dashboard looked good ("peeking").

### Q&A — Section 7

**Basic**

**Q107. What is MLOps?**
MLOps is the practice of deploying and maintaining ML models in production reliably: versioning data, code and models, automating training and deployment, and monitoring models after release. It extends DevOps because ML systems also depend on data, which changes, and they fail silently by returning confident wrong numbers. In practice it means pipelines, a registry, monitoring and retraining rules.

**Q108. What does an experiment tracker like MLflow give you?**
It records each run's parameters, metrics, artifacts, code version and data version so you can compare runs and reproduce the winner. Without it, "which data and settings produced the model in production?" becomes guesswork. MLflow also packages models in a standard format and has a registry for versioning and promotion.

**Q109. What is a model registry?**
A model registry is a versioned catalogue of trained models with their lineage, metadata and lifecycle state, such as which version is the current champion. It's where approvals happen and what deployment pulls from, so you can audit what ran when and roll back in minutes. In regulated finance it also stores the documentation model-risk teams review.

**Q110. What is a feature store and what problem does it solve?**
A feature store manages features so the same definitions are used for training and serving: an offline store for historical, point-in-time training data and an online store for low-latency lookups. It prevents training–serving skew and look-ahead leakage from naive joins, and lets teams reuse features. For batch-only use cases, a well-governed table with as-of joins can be enough.

**Q111. Batch vs real-time inference?**
Batch inference scores many records on a schedule and stores the results; real-time inference scores each request synchronously within a latency budget. Nightly credit scores for all accounts are batch; a fraud check during card authorisation is real-time. Batch is cheaper and simpler, so I only go real-time when the decision truly needs fresh inputs.

**Q112. Data drift vs concept drift?**
Data drift is a change in the input distribution; concept drift is a change in the relationship between inputs and the target. If more young customers apply, that's data drift; if fraudsters change tactics so the same transaction pattern now means fraud, that's concept drift. Data drift can be detected without labels; concept drift usually needs fresh labels to confirm.

**Intermediate**

**Q113. What is PSI and how do you interpret it?**
PSI, the Population Stability Index, measures how much a variable's distribution has shifted by binning the reference distribution and summing (actual% − expected%) × ln(actual%/expected%) across bins. A common rule of thumb is below 0.1 stable, 0.1 to 0.25 worth investigating, above 0.25 significant. If a debt-to-income feature moves from 50/30/20% across three bins to 30/40/30%, PSI is about 0.17, a moderate shift.

**Q114. How does the KS test detect drift, and what's its pitfall?**
The two-sample KS test compares two empirical cumulative distributions and uses the maximum gap between them as its statistic, with a p-value for whether they could come from the same distribution. Its pitfall is that with very large samples tiny, harmless differences become statistically significant. So I alert on the size of the gap and on important features, not just the p-value.

**Q115. How do you monitor a model whose labels arrive months later?**
I monitor proxies until labels arrive: input data quality, feature drift with PSI or KS, the distribution of predicted scores, and the predicted positive rate. I'd weight drift by feature importance so I focus on what affects predictions, and track early partial labels like 30-day delinquency for a 12-month default model. When full labels arrive, I backfill true performance and calibration.

**Q116. How would you decide when to retrain?**
I'd combine a schedule with drift- and performance-based triggers, and always diagnose before retraining. A scheduled monthly retrain is the floor; a big PSI jump on important features or a drop in performance on fresh labels triggers an earlier one, but if the cause is a broken upstream feed, I fix the feed instead. Every retrained model goes through champion–challenger comparison before promotion.

**Q117. Shadow deployment vs canary vs A/B test?**
Shadow runs the new model on live traffic without acting on its output, canary routes a small share of real traffic to it, and an A/B test randomly splits traffic to measure the causal effect on a business metric. Shadow is the safest and checks latency and agreement; canary checks operational safety with limited exposure; A/B proves business value. For fraud I'd often rely on shadow plus a careful limited rollout, because letting fraud through to measure isn't acceptable.

**Advanced**

**Q118. How do you make an ML training run reproducible?**
I version everything that determines the model: the code commit, an immutable data snapshot, the feature definitions, hyperparameters, random seeds and the container image with pinned library versions. I log all of that with the run in MLflow and build training as a pipeline rather than a notebook. Some GPU operations are non-deterministic, so I enable deterministic modes where it matters and otherwise aim for statistically equivalent results.

---

## 8. Statistics essentials

### 8.1 Distributions

**Definition.** A **probability distribution** describes how likely each possible value of a random variable is. Discrete distributions (binomial, Poisson) assign probabilities to counts; continuous distributions (normal, log-normal, Student-t) assign densities to ranges. Real financial returns are **fat-tailed**: extreme moves happen far more often than a normal distribution predicts.

**Drill-down.**

| Distribution | Describes | Parameters | Finance example |
|---|---|---|---|
| Bernoulli | One yes/no trial | p | Does this loan default? |
| Binomial | Number of successes in n trials | n, p | Number of defaults in a pool of 1,000 loans (if independent) |
| Poisson | Count of events per interval | λ (rate) | Trades per second, fraud alerts per hour |
| Normal (Gaussian) | Symmetric bell curve | μ, σ | Approximate model of daily returns; measurement error |
| Log-normal | Variable whose log is normal; positive, right-skewed | μ, σ of log | Stock prices, transaction amounts, market caps |
| Student-t | Bell curve with fatter tails | degrees of freedom ν | Better fit to daily returns than normal |
| Exponential | Waiting time between Poisson events | λ | Time between trades |
| Uniform | All values equally likely | a, b | Random initialisation, simulations |

- **Moments.** *Mean* (centre), *variance/standard deviation* (spread), *skewness* (asymmetry; equity returns are often negatively skewed: crashes are sharper than rallies), *kurtosis* (tail heaviness; normal has kurtosis 3, excess kurtosis 0).
- **Why it matters for ML:** choice of loss (MSE assumes normal-ish errors), outlier handling, risk models (VaR under normality underestimates tail risk), simulation, and choosing tests.
- **Independence caveat:** loan defaults are correlated in a recession, so the binomial badly underestimates the chance of many defaults at once (a lesson from 2008).

**Theoretical example (fat tails).**
```
Under a normal model with 1% daily volatility, a −5% day is a 5-sigma event.
P(Z < −5) ≈ 2.9 × 10⁻⁷ → about once in 3.5 million trading days ≈ once in ~14,000 years.
Real equity markets have produced many such days within a few decades (e.g. Oct 1987,
2008, March 2020). The normal model is wrong in exactly the region risk managers care about.
```
**Analogy.** A normal distribution is a calm lake with small waves; real markets are a lake that occasionally gets a tsunami that the "calm lake" model says shouldn't happen in recorded history.

### 8.2 Central limit theorem and the law of large numbers

**Definition.** The **law of large numbers** says the sample average converges to the true mean as the sample grows. The **central limit theorem (CLT)** says that the distribution of the average of many independent, identically distributed samples with finite variance is approximately normal, regardless of the original distribution, with standard error σ/√n.

**Drill-down.**
- **Standard error (SE)** = σ/√n: the uncertainty of an average shrinks with the square root of sample size (4× data → half the uncertainty).
- **Why it matters:** it justifies normal-based confidence intervals and z/t-tests for averages and proportions (conversion rates, hit rates, mean errors), even when individual values are skewed.
- **Limits:** needs independence and finite variance; converges slowly for heavily skewed or fat-tailed data; fails for dependent data such as overlapping returns (use block bootstrap or Newey–West instead).

**Theoretical example.** Individual transaction amounts are heavily right-skewed. Take the average of 100 random transactions, repeat 10,000 times: the histogram of those averages is close to a bell curve centred on the true mean, with width σ/10.

### 8.3 Hypothesis tests and p-values

**Definition.** A **hypothesis test** assesses whether observed data are consistent with a default assumption, the **null hypothesis** (H₀, e.g. "no difference"). The **p-value** is the probability, assuming H₀ is true, of getting a result at least as extreme as the one observed; if it's below a pre-chosen significance level α (often 0.05), you reject H₀.

**Drill-down.**
- **Steps.** (1) State H₀ and the alternative H₁. (2) Choose α. (3) Pick a test and compute the test statistic. (4) Compute the p-value. (5) Reject or fail to reject H₀. (6) Report effect size and a confidence interval, not just "significant".
- **Errors.**

| | H₀ true | H₀ false |
|---|---|---|
| Reject H₀ | **Type I error** (false positive), rate α | Correct (power = 1 − β) |
| Fail to reject | Correct | **Type II error** (false negative), rate β |

- **Power** depends on effect size, sample size, noise and α. Underpowered tests miss real effects.
- **What a p-value is NOT:** the probability H₀ is true; the probability the result is due to chance; a measure of effect size or importance.
- **One- vs two-sided:** two-sided unless you committed in advance to only caring about one direction.
- **Common tests.**

| Test | Question | Example |
|---|---|---|
| One-/two-sample t-test | Is a mean different / are two means different? | Mean forecast error of two models |
| Paired t-test / Wilcoxon signed-rank | Same items measured twice | Two models' errors on the same companies |
| z-test for proportions | Are two rates different? | A/B conversion or hit rates |
| Chi-square test | Are categorical variables independent? | Default rate across regions |
| Mann–Whitney U | Do two distributions differ (non-parametric)? | Skewed transaction amounts |
| KS test | Do two continuous distributions differ? | Drift detection |
| McNemar's test | Do two classifiers err differently on the same data? | Model A vs B on one test set |
| DeLong test / bootstrap | Are two AUCs different? | Comparing fraud models |
| ADF / KPSS | Stationarity | Price vs return series |

- **Bootstrap:** resample the data with replacement thousands of times and recompute the statistic to get its distribution; works for almost any metric (PR-AUC, F1). For time series use a block bootstrap.

**Theoretical example.** A model predicts earnings beat/miss for 100 companies and is right 60 times. Is it better than a coin (50%)?
```
H₀: p = 0.5   H₁: p ≠ 0.5   α = 0.05
SE under H₀ = √(0.5·0.5/100) = 0.05
z = (0.60 − 0.50)/0.05 = 2.0   → two-sided p ≈ 0.046   → reject H₀ at 5% (barely)
Caveats: if most companies beat consensus historically (base rate is often well above 50%),
the right null is "always predict beat", not a coin flip. Choose the baseline carefully.
```
**Analogy.** A courtroom: H₀ is "innocent until proven guilty". The p-value asks "if they were innocent, how surprising is this evidence?" Failing to convict isn't proof of innocence.

### 8.4 Confidence intervals

**Definition.** A **confidence interval (CI)** is a range computed from sample data by a procedure that, over repeated samples, contains the true parameter a stated percentage of the time (e.g. 95%). It conveys both the estimate and its uncertainty.

**Drill-down.**
- **Formula (normal approximation):** estimate ± z × SE, with z = 1.96 for 95%. For a proportion: p̂ ± 1.96·√(p̂(1 − p̂)/n). For small samples of means use the t-distribution. For complex metrics use the bootstrap (percentile intervals).
- **Interpretation:** "We're 95% confident" refers to the method's long-run hit rate. Strictly, the true value is either in this particular interval or not (frequentist view). A Bayesian **credible interval** does mean "95% probability the parameter is in here, given the prior and data".
- **Width** shrinks with √n; doubling precision needs 4× the data.
- **Link to tests:** if a 95% CI for a difference excludes 0, the two-sided test rejects at α = 0.05.

**Theoretical example.** Same model: 60 correct out of 100.
```
SE = √(0.6·0.4/100) = 0.049
95% CI = 0.60 ± 1.96·0.049 = 0.60 ± 0.096 → [0.504, 0.696]
Barely excludes 0.5. With 400 predictions at 60%, SE = 0.0245 and the CI is [0.552, 0.648].
Always report model metrics with an interval: "PR-AUC 0.42 (95% bootstrap CI 0.39–0.45)".
```
**Analogy.** A weather forecaster saying "between 18 and 24 degrees" instead of "21": the range tells you how much to trust the number.

### 8.5 Multiple testing

**Definition.** The **multiple comparisons problem** is that running many hypothesis tests increases the chance that some come out "significant" purely by chance. Corrections like **Bonferroni** (controls the family-wise error rate) and **Benjamini–Hochberg** (controls the false discovery rate) adjust thresholds to compensate.

**Drill-down.**
- **Family-wise error rate (FWER):** probability of at least one false positive. **False discovery rate (FDR):** expected share of false positives among your discoveries.
- **Bonferroni:** use α/m for each of m tests. Simple, conservative, loses power.
- **Benjamini–Hochberg (BH):** sort p-values; find the largest i with p₍ᵢ₎ ≤ (i/m)·q; reject tests 1..i. More power, suitable for feature screening.
- **In finance this is everywhere:** feature mining, strategy backtests ("factor zoo"), checking many segments in an A/B test, monitoring hundreds of features for drift.

**Theoretical example.**
```
Test 20 useless features at α = 0.05:
P(at least one "significant") = 1 − 0.95²⁰ ≈ 0.64   → you'll probably "discover" something.
Bonferroni: per-test threshold 0.05/20 = 0.0025.

BH with m = 5, q = 0.05, sorted p-values [0.001, 0.012, 0.025, 0.041, 0.20]:
thresholds (i/5)·0.05 = [0.010, 0.020, 0.030, 0.040, 0.050]
0.001 ≤ 0.010 ✓   0.012 ≤ 0.020 ✓   0.025 ≤ 0.030 ✓   0.041 > 0.040 ✗   0.20 > 0.05 ✗
→ BH rejects 3 tests; Bonferroni (0.01) would reject only 1.
```
**Analogy.** Flip 20 coins five times each; one of them will probably come up heads every time. That doesn't make it a magic coin.

### 8.6 Correlation vs causation

**Definition.** **Correlation** measures how strongly two variables move together; **causation** means changing one variable produces a change in the other. Correlation can arise without causation from **confounders** (a third variable driving both), reverse causality, selection effects, shared trends, or chance.

**Drill-down.**
- **Pearson correlation:** strength of *linear* relationship, in [−1, 1]; sensitive to outliers.
- **Spearman rank correlation:** Pearson on ranks; captures any *monotonic* relationship; robust to outliers. The **information coefficient (IC)** in quant finance is usually the Spearman correlation between predicted and realised cross-sectional returns.
- **Correlation of zero ≠ independence:** y = x² over symmetric x has zero Pearson correlation but perfect dependence.
- **Spurious correlation of trending series:** two unrelated series that both trend upward look highly correlated in levels; check correlation of changes (returns).
- **Establishing causation:** randomised experiments (A/B tests); otherwise causal-inference methods (difference-in-differences, instrumental variables, regression discontinuity, propensity scores) with explicit assumptions.
- **Why ML people should care:** models exploit correlations; if a correlation is driven by a confounder that changes, the model breaks (concept drift). SHAP values are not causal effects.

**Theoretical example 1 (Pearson vs Spearman).**
```
x = [1, 2, 3, 4, 5],  y = [2, 4, 6, 8, 100]
Spearman = 1.0 (perfectly monotonic)
Pearson ≈ 0.74 (one outlier breaks linearity)
```
**Theoretical example 2 (confounder).**
```
Observation: stocks with more news articles last month had higher volatility this month.
Does news cause volatility? Confounder: a corporate event (merger, earnings shock) drives both
news coverage and volatility. Controlling for events, the effect largely disappears.
```
**Analogy.** Ice-cream sales and drowning deaths rise together; summer causes both.

### 8.7 A/B test sample size intuition

**Definition.** The **sample size** of an A/B test is the number of units per group needed to detect a chosen **minimum detectable effect (MDE)** with a given significance level α and power (1 − β). It grows with the variance of the metric and shrinks with the square of the effect you want to detect.

**Drill-down.**
- **Rule of thumb (Lehr's rule)** for α = 0.05 two-sided and 80% power: n per group ≈ 16·σ²/δ², where δ is the absolute difference to detect. For a proportion, σ² = p(1 − p).
- **Implications.** Halving the MDE needs **4×** the sample. Rare-event metrics (fraud rate) need enormous samples; use more sensitive metrics, variance reduction (CUPED: adjust by pre-experiment behaviour), or longer tests.
- **Practices.** Fix n and duration in advance; run full weeks to cover weekly cycles; don't peek and stop early (inflates false positives) unless using a sequential design; check sample ratio mismatch (a 50/50 split that comes out 52/48 signals a bug).

**Theoretical example.**
```
Baseline: 10% of analysts click "accept" on a model-generated alert. Detect +1 point (10% → 11%).
n ≈ 16 · 0.10·0.90 / 0.01² = 16 · 0.09 / 0.0001 = 14,400 per group
Detect +2 points instead: 16 · 0.09 / 0.0004 = 3,600 per group (half the effect → ¼ the sample)
If only 500 alerts/day are shown, the 1-point test needs ~58 days. Is that worth it?
```
**Analogy.** Hearing a whisper in a noisy room: the quieter the whisper (smaller effect) or the noisier the room (higher variance), the longer you need to listen.

**Common traps (Section 8)**
- Saying the p-value is "the probability the null hypothesis is true".
- Treating "not significant" as "no effect" (could be underpowered).
- Peeking at an A/B test daily and stopping when it crosses 0.05.
- Testing dozens of segments and reporting the one that's significant.
- Assuming normal returns in risk calculations.
- Treating overlapping daily observations of multi-day returns as independent (inflates significance).

### Q&A — Section 8

**Basic**

**Q119. What is a p-value?**
A p-value is the probability of seeing a result at least as extreme as the observed one if the null hypothesis were true. A small p-value means the data would be surprising under the null, so we reject it at our chosen α. It is not the probability that the null is true, and it says nothing about how large or important the effect is.

**Q120. What are Type I and Type II errors?**
A Type I error is a false positive, rejecting a null hypothesis that's actually true; a Type II error is a false negative, failing to detect a real effect. α controls the Type I rate, and power, which is one minus the Type II rate, depends on sample size and effect size. In fraud terms, a Type I error is a false alarm and a Type II error is a missed fraud.

**Q121. What is a confidence interval?**
A confidence interval is a range built by a procedure that captures the true value a stated percentage of the time across repeated samples. For a model that's right on 60 of 100 earnings calls, the 95% interval for its hit rate is roughly 50% to 70%, which shows how little 100 predictions prove. I report metrics with intervals, usually from a bootstrap.

**Q122. Correlation vs causation?**
Correlation means two variables move together; causation means changing one changes the other. Correlation can come from a confounder, reverse causality, shared trends or chance, like news volume and volatility both being driven by a corporate event. To claim causation you need a randomised experiment or a causal-inference design with explicit assumptions.

**Q123. Pearson vs Spearman correlation?**
Pearson measures linear association on the raw values; Spearman measures monotonic association using ranks. Spearman is robust to outliers and non-linear but monotonic relationships, which is why quants use it as the information coefficient for ranking signals. For x = 1 to 5 and y = 2, 4, 6, 8, 100, Spearman is 1.0 while Pearson is only about 0.74.

**Q124. What is the central limit theorem and why does it matter?**
The CLT says the average of many independent samples is approximately normally distributed, whatever the original distribution, with standard error σ/√n. It's why we can put normal-based confidence intervals on averages and rates, like an A/B test's conversion rate or a model's mean error. It needs independence, so for autocorrelated financial data I'd use a block bootstrap or Newey–West errors instead.

**Intermediate**

**Q125. Why are financial returns not normally distributed, and why does it matter?**
Returns have fat tails and are often negatively skewed, so extreme moves happen far more often than a normal distribution predicts; volatility also clusters. Under a normal model with 1% daily volatility, a 5% drop should happen roughly once in thousands of years, yet markets have had many such days in a few decades. Risk models that assume normality underestimate tail risk, so practitioners use Student-t distributions, historical simulation or stress tests.

**Q126. What is the multiple comparisons problem?**
Running many tests raises the chance that some look significant by luck: testing 20 useless features at 5% gives about a 64% chance of at least one false discovery. Bonferroni divides α by the number of tests; Benjamini–Hochberg controls the false discovery rate and keeps more power. In finance, backtesting many strategies on the same history is the same problem.

**Q127. How big should an A/B test be?**
It depends on the baseline variance and the smallest effect worth detecting; a rule of thumb for 5% significance and 80% power is n per group ≈ 16 × variance / effect². For a 10% baseline rate and a 1-point lift, that's about 14,400 per group, and halving the effect quadruples the sample. I fix the sample size in advance and don't stop early when the dashboard looks good.

**Advanced**

**Q128. How would you test whether model B is really better than model A on the same test set?**
I'd use a paired test, because both models are scored on the same examples. For accuracy-type metrics, McNemar's test on the disagreements; for AUC, DeLong's test; for any metric, a paired bootstrap that resamples test rows (or blocks of dates for time series) and computes the difference each time. If the 95% interval for the difference excludes zero and the gain matters to the business, B wins.

---
## 9. Scenario questions (mixed)

These pull several sections together. Structure each answer as: **verdict → the reasoning → what I'd check or do next.**

**Q129. Your fraud model has 99% accuracy. Is it good?**
Not necessarily; on its own that number tells me almost nothing. If fraud is 1% of transactions, a model that never flags anything is also 99% accurate with zero recall. I'd ask for the confusion matrix, precision and recall at the operating threshold, PR-AUC versus the base rate, and the expected cost or recall at our daily review capacity. For example, with 10,000 transactions and 100 frauds, catching 80 with 70 false alarms is 99.1% accurate, but the useful facts are 80% recall and 53% precision.

**Q130. The model looked great offline but performs badly in production. How do you debug it?**
I'd assume a mismatch between the offline setup and reality and check the usual suspects in order. First, leakage in the offline evaluation: look-ahead features, random splits on time data, preprocessing fit on all data, duplicates. Second, training–serving skew: compare the features the model received in production against the same rows recomputed by the training pipeline. Third, drift: PSI on inputs and scores between the training window and now. Fourth, a different population or base rate, a changed threshold, or labels defined differently in production. I'd log production inputs and replay them through the offline pipeline to find the first divergence.

**Q131. How would you find and fix data leakage in a time-series backtest?**
I'd audit every feature's timestamp against the prediction time and check the validation design. Concretely: confirm fundamentals are joined on filing dates with point-in-time values, rolling features are shifted so they exclude the current bar, labels are forward-looking and kept out of feature code, and the split is walk-forward with a purge gap at least as long as the label horizon. A quick test is to shift every feature one more period into the past: if performance collapses, the model was relying on information right at, or after, the decision time. Then I'd rerun with the fixes and expect a lower, more honest number.

**Q132. A teammate's model predicts whether companies beat earnings estimates with 0.95 ROC-AUC. Your reaction?**
Excitement, then strong suspicion: that's far above what this problem usually allows, so I'd look for leakage before anything else. I'd check whether any feature is computed after the announcement (post-announcement returns, revised consensus, actual-reported fields), whether consensus is point-in-time, and whether the split is by time and by date. I'd look at the top SHAP features for anything that "knows" the answer. Then I'd compare against a simple baseline like "beat if the company beat last quarter".

**Q133. Feature importance shows the company identifier is the top feature. What does that tell you?**
The model is memorising companies rather than learning transferable patterns, and the validation is probably letting it. If the same companies appear in training and validation, the ID tells it each company's historical beat rate, which may be partly legitimate but won't generalise to new or changed companies. I'd validate with GroupKFold by company, or at least in a time split, and replace the raw ID with meaningful, point-in-time features such as the company's historical beat rate computed only from past quarters.

**Q134. After a sudden market shock, a credit model's performance drops sharply. What do you do?**
I'd treat it as concept drift plus prior shift and act in stages. Immediately: monitor more closely, check whether scores and approval rates have moved, and consider conservative overlays like a tighter threshold agreed with risk, because the old relationships may not hold. Then: diagnose which features drifted and whether the default rate itself changed, retrain or recalibrate on the most recent data with care, since there's little post-shock data, and stress-test the model on past crises. Finally: add the episode to the validation suite so future models are tested on regime changes.

**Q135. A loan officer asks why the model declined an applicant. How do you answer?**
I'd give a per-applicant explanation in plain terms, based on SHAP values or scorecard points, listing the top factors that pushed the risk up. For example: high debt-to-income relative to approved applicants, a recent missed payment, and short credit history. In regulated lending these become adverse-action reason codes, so the model should be designed for it: monotonic constraints, sensible features, and documentation. I'd be clear that these explain the model's decision, not a causal verdict on the person.

**Q136. Design anomaly detection for a real-time price feed with no labels.**
I'd start with simple, robust rules and layer ML on top. Layer one: per-instrument checks such as rolling median and MAD z-scores on returns, stale-price detection, cross-venue price disagreement and volume spikes, all computed from past data only. Layer two: an isolation forest or similar on combined features (return, spread, volume, cross-venue gap) to catch unusual combinations. I'd set thresholds by expected alert volume, collect analyst feedback on alerts to build labels over time, and measure recall on a list of known historical incidents. Latency and false-alarm rate are the operational metrics.

**Q137. You have only 800 labelled filings to classify into 12 categories. Approach?**
With that little data, I'd lean on pretrained models rather than train from scratch. First baseline: sentence embeddings plus logistic regression, and TF-IDF plus logistic regression, evaluated with stratified cross-validation and macro-F1. Second: an LLM few-shot classifier with clear category definitions, which may beat both on rare categories. Third: use the LLM to label more data, audit a sample, and fine-tune a small encoder. I'd also check if 12 categories are well-defined, because label ambiguity often limits accuracy more than the model does.

**Q138. You trained a PD model with SMOTE and class weights, and finance wants probabilities for expected-loss calculations. Problem?**
Yes: the predicted probabilities will be inflated, because both techniques make defaults look more common than they really are. Expected loss uses PD × LGD × EAD, so inflated PDs overstate reserves. I'd recalibrate on an untouched validation set with the true base rate, using Platt scaling or isotonic regression, verify with a reliability diagram and Brier score, or retrain without resampling and simply tune the threshold for decisions.

**Q139. Model B beats model A by 0.01 AUC. Do you ship B?**
Not on that number alone. I'd check whether the difference is statistically real with a paired bootstrap or DeLong test, whether it holds across time periods and segments, and whether it shows up in the business metric at our operating threshold. I'd also weigh costs: latency, complexity, explainability, and maintenance. A 0.01 gain that's within noise, or that comes with a much harder-to-explain model in a regulated setting, often isn't worth it.

**Q140. You have 300 features and 2,000 rows. What worries you, and what do you do?**
Overfitting and false discoveries: with that many features per row, some will look predictive by pure chance. I'd start with strong regularization (L1 or Elastic Net logistic regression) or a shallow, heavily regularized gradient boosting model, use cross-validation that respects time and groups, and do feature selection inside the CV loop, not before it. I'd also cut features using domain knowledge and correlation clustering, and keep a final holdout untouched.

**Q141. Your news classifier scores 0.96 F1 in validation but 0.81 on new data. You discover stories are syndicated across outlets. What happened?**
Near-duplicate leakage: the same story, lightly edited, appeared in both training and validation, so validation measured memorisation. I'd deduplicate with near-duplicate detection (MinHash or embedding similarity), then split by story cluster and by time, so all copies of a story land on one side and validation is later than training. The re-measured validation score should be close to the 0.81 seen on new data, and that's the honest number to improve on.

**Q142. The product team wants to use an LLM for everything. When would you push back in favour of classical ML?**
When the task is structured, high-volume, latency-sensitive, or needs calibrated probabilities and auditability. Credit scoring on tabular data, fraud scoring at authorisation time, and time-series anomaly detection are better served by gradient boosting or statistical methods: cheaper, faster, more stable and easier to validate. LLMs shine on unstructured text, extraction and reasoning, and a good design often combines both, for example LLM-extracted features from earnings calls feeding a gradient-boosted model.

**Q143. Precision on the fraud model dropped noticeably overnight with no code change. Where do you look?**
At the data first, because no code change means something upstream or in the world changed. I'd check data-quality monitors for nulls, schema or unit changes in key features, feature and score PSI against yesterday, the volume and mix of transactions (a new merchant, a promotion, a holiday), and whether the alert rate jumped, which would point to score inflation. If a feed broke, I'd fix it or fall back; if real behaviour changed, I'd adjust the threshold temporarily and investigate retraining.

**Q144. Walk me through how you'd build an "earnings beat" model end to end.**
I'd start by defining the decision and label precisely, then build point-in-time data, a time-respecting validation, a simple baseline and a stronger model, and finally deployment and monitoring. Label: actual EPS above the point-in-time consensus at a fixed time before the announcement. Features: estimate revisions and dispersion, past surprise history, guidance changes, sector and macro context, and text features from recent news and the last earnings call, all with as-of timestamps. Validation: walk-forward by quarter with purging and splitting by date, metric chosen with the user (precision@k for a screen, log loss if probabilities are consumed). Models: a historical-beat-rate baseline, logistic regression, then LightGBM with SHAP for explanations. Production: batch scoring before each earnings season, registry and lineage, drift monitoring, and quarterly retraining via champion–challenger.

**Q145. How does classical ML experience show up in your LLM and RAG work?**
The same disciplines apply directly, just to different artifacts. Evaluation sets must not leak into prompts or fine-tuning data; retrieval is evaluated with ranking metrics like recall@k and MRR; LLM classifiers need calibration checks before their confidence is trusted; and production LLM systems drift as content and user behaviour change, so they need monitoring and regression tests. In my own work, `[your example: e.g. a retrieval evaluation set, a classifier you distilled from LLM labels, or drift you caught in production]`.

---

## 10. Cheat sheet

### Definitions in one breath
- **Overfitting:** great on training, poor on new data (high variance). **Underfitting:** poor on both (high bias).
- **Bias–variance:** error ≈ bias² + variance + noise; complexity trades one for the other.
- **L1** zeroes weights (selection); **L2** shrinks all weights; in sklearn **C = 1/λ**.
- **Leakage:** using information not available at prediction time. In finance: look-ahead, restatements, survivorship, overlapping labels.
- **Bagging** reduces variance (random forest); **boosting** reduces bias (XGBoost/LightGBM/CatBoost).
- **Data drift** = P(X) changes; **concept drift** = P(y|X) changes; **prior shift** = P(y) changes.
- **p-value:** P(data this extreme | H₀ true). Not P(H₀ true).

### Formulas
| Quantity | Formula |
|---|---|
| Precision / Recall | TP/(TP+FP) / TP/(TP+FN) |
| F1 | 2PR/(P+R) |
| FPR | FP/(FP+TN) |
| Log loss | −mean[y ln p + (1−y) ln(1−p)] |
| Brier | mean (p − y)² |
| R² | 1 − SSE/SST |
| Gini impurity | 1 − Σpₖ² |
| Entropy | −Σpₖ log₂ pₖ |
| Sigmoid | 1/(1 + e^(−z)) |
| Softmax | e^(zᵢ)/Σe^(zⱼ) |
| GD update | θ ← θ − η∇L |
| Adam | m = β₁m + (1−β₁)g; v = β₂v + (1−β₂)g²; θ −= η·m̂/(√v̂ + ε) |
| Attention | softmax(QKᵀ/√d_k)V |
| TF-IDF | tf × ln(N/df) (sklearn uses a smoothed variant) |
| Cosine similarity | a·b/(‖a‖‖b‖) |
| PSI | Σ(A% − E%)·ln(A%/E%); <0.1 stable, 0.1–0.25 watch, >0.25 act (rule of thumb) |
| Cost-optimal threshold | C_FP/(C_FP + C_FN) (calibrated probabilities) |
| Standard error of mean | σ/√n |
| 95% CI for a proportion | p̂ ± 1.96√(p̂(1−p̂)/n) |
| A/B sample size (α=0.05, 80% power) | n per group ≈ 16σ²/δ²; proportion σ² = p(1−p) |
| Bootstrap OOB share | (1 − 1/n)ⁿ → e⁻¹ ≈ 36.8% |

### Worked numbers to remember
- 100 transactions, 10 fraud, flagged 12, 8 correct → accuracy 94%, precision 66.7%, recall 80%, F1 0.727.
- −ln(0.9) = 0.105; −ln(0.1) = 2.30; −ln(0.01) = 4.61.
- 10 sigmoid layers → gradient factor ≤ 0.25¹⁰ ≈ 10⁻⁶.
- 20 tests at α = 0.05 → 64% chance of at least one false positive.
- 60/100 correct → 95% CI ≈ [50%, 70%].
- 10% baseline, +1 pt lift → ~14,400 per group.

### Which model when
| Need | Pick |
|---|---|
| Tabular accuracy | LightGBM / XGBoost / CatBoost (early stopping) |
| Explainable, regulated | Logistic regression scorecard; GBM + monotonic constraints + SHAP |
| Text baseline | TF-IDF + logistic regression |
| Text at volume | Fine-tuned small encoder (FinBERT), LLM for hard cases |
| No labels, anomalies | Robust z-score/MAD, isolation forest |
| Clusters | k-means (round), DBSCAN/HDBSCAN (shapes + noise) |
| Compress correlated features | PCA (scaled, fit on train) |
| Volatility | GARCH; GBM on rolling features |

### Which metric when
| Situation | Metric |
|---|---|
| Rare positives (fraud) | PR-AUC, recall@capacity, expected cost |
| Probabilities consumed (PD) | Log loss, Brier, calibration curve |
| Ranking (screens, RAG) | Precision@k, NDCG, MRR, Spearman IC |
| Multi-class with rare class | Macro-F1, per-class recall |
| Forecast, robust | MAE, WAPE, MASE (not MAPE near zero) |
| Forecast, big misses matter | RMSE |

### Finance time-series checklist
1. Prediction timestamp defined. 2. Every feature as-of that timestamp (filing dates, point-in-time, shift(1)). 3. No survivorship. 4. Walk-forward split by date, with purge ≥ label horizon. 5. Baseline = random walk / historical rate. 6. Transaction costs and capacity. 7. Count the variants you tried.

### PyTorch loop in six lines
`model.train()` → `opt.zero_grad()` → `loss = loss_fn(model(x), y)` → `loss.backward()` → `opt.step()` → `model.eval()` + `torch.no_grad()` for validation.

---

## 11. Top 20 most likely questions

| # | Question | Where |
|---|---|---|
| 1 | Explain the bias–variance trade-off. | Q10, §1.4 |
| 2 | What is overfitting and how do you prevent it? | Q8, Q11, §1.5 |
| 3 | L1 vs L2 regularization? | Q12, §1.5 |
| 4 | What is data leakage? Give finance examples. | Q13, Q14, Q17, §1.6 |
| 5 | Why can't you randomly split stock data? What do you use instead? | Q100, Q99, §6.3–6.4 |
| 6 | Your fraud model is 99% accurate. Good? | Q129, Q15 |
| 7 | Precision vs recall; when do you prefer each? | Q51, §3.1 |
| 8 | ROC-AUC vs PR-AUC? | Q54, §3.2 |
| 9 | How do you handle class imbalance? | Q18, Q19, §1.7 |
| 10 | Random forest vs gradient boosting (bagging vs boosting)? | Q33, Q32, Q38 |
| 11 | XGBoost vs LightGBM vs CatBoost? | Q39 |
| 12 | What is calibration and why does it matter in finance? | Q59, Q138 |
| 13 | Explain gradient descent and the learning rate. | Q67, Q69 |
| 14 | Adam vs AdamW? | Q75 |
| 15 | What is backpropagation / vanishing gradients? | Q70, Q76 |
| 16 | Explain self-attention; BERT vs GPT. | Q80, Q89 |
| 17 | FinBERT or an LLM for sentiment at scale? | Q92, §5.4 |
| 18 | Data drift vs concept drift; how do you monitor (PSI, KS)? | Q112, Q113, Q114 |
| 19 | Great offline, bad in production: how do you debug? | Q130 |
| 20 | What is a p-value / confidence interval? | Q119, Q121 |

**Before the interview:** fill every `[your example]` with something real, rehearse Q129–Q131 and Q144 out loud (they're the most likely scenario questions), and redo the worked examples in §3.1, §1.6 and §4.2 on paper once so the numbers come naturally.
