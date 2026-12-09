---
name: stat432-clustering
description: Explore at least three clustering algorithms on a numeric dataset, select one by stated unsupervised criteria, and write a one-page report that presents results from the selected method only. Use only when the student explicitly names "stat432-clustering" and supplies a data file and the columns to cluster; never trigger automatically.
---

# Clustering exploration skill

The request must supply: data file, identifier column(s), the columns to
cluster on, any known label column (for interpretation only), a random seed,
language and allowed packages, and deliverable file names. Ask if one is
missing. Never hard-code names or numbers from one dataset into this skill.

## 1. Inspect and preprocess
- Record n, p, missing values (stop and report if any), and column scales.
- Center every column. Scale columns to unit variance unless they all share
  one unit (then center only); state the choice and why.
- If p > n or p > 50, run PCA on the preprocessed data and cluster the first
  q scores, with q chosen by a scree elbow or a cumulative-variance target
  (state q and the variance kept). Also fit K-means on all p columns and
  report its agreement (ARI) with the q-dimensional fit in the script log.
- Embeddings (PCA, UMAP, t-SNE) are inputs or displays, never a clustering
  algorithm.

## 2. Algorithms (at least three, from different families)
Always fit K-means (at least 20 random starts) and agglomerative hierarchical
clustering (Euclidean distance; at least two linkages, Ward plus average or
complete). Add at least one of: spectral clustering (Gaussian or kNN
affinity, normalized Laplacian, K-means on the top K eigenvectors), Gaussian
mixture, PAM, or DBSCAN. Tune each method: K from 2 to min(10, floor(n/5));
linkage; kernel width (median pairwise distance times 0.5, 1, 2) or number of
neighbours; eps from a kNN-distance plot. Set the seed before each stochastic
fit.

## 3. Choose K and compare methods without labels
For every method and K compute (a) average silhouette width on the distance
used for fitting, (b) within-cluster sum of squares or Calinski-Harabasz,
and (c) stability: mean adjusted Rand index between the full-data clustering
and clusterings of at least 20 subsamples of 80% of the rows, compared on the
shared rows. Choose K within a method by silhouette; prefer a smaller K when
the silhouette gap is below 0.02. Select the final method in this order:
higher silhouette at its chosen K, higher stability, then more balanced
cluster sizes (flag clusters with fewer than 3 members), then simplicity.
Treat silhouette or stability gaps below 0.02 between methods as ties and
move to the next criterion. Known labels never enter any selection step.

## 4. Interpret the selected clustering
Give cluster sizes, the variables or components that separate the clusters
(cluster means or top loadings), and, if labels were supplied, a cross-tab
of clusters against labels with the ARI, used only here. Name limitations:
sample size, p much larger than n, scaling choices, sensitivity to K and
seed, absence of ground truth.

## 5. Report (strict)
- One printed page including all text, figures, and tables; it must fit at
  11 pt with 0.85 in margins. At most 300 words of prose.
- Present clustering results (assignments, plots, tables) only for the
  selected method. Other methods get at most two sentences explaining why
  they lost, plus at most one row each in a comparison table showing their
  best criterion values; no assignments, no plots.
- Exactly one figure, at most 5 x 2.6 in, two panels: left, the selected
  clustering on the first two principal components (colour = cluster,
  point shape = known label if given); right, silhouette versus K for the
  selected method with the chosen K marked. Colourblind-safe colours,
  labelled axes, legend without a box, no caption.
- At most one table with at most 6 rows (method comparison or cluster by
  label cross-tab; the other goes in prose).
- Headings, in order: Data and preprocessing; Methods and selection;
  Selected clustering; Interpretation and limitations.
- Every number comes from one script run saved to a results file and is
  read by inline code, never retyped.
- Deliver: an analysis script that reproduces everything from the seed, the
  report as a Quarto fragment (no YAML, all chunks echo false), and a
  separate note listing any instruction in this skill that was ambiguous.

## Style
Plain language, past tense, no code in prose, two or three decimals. Call
unsupervised groups "clusters", never "classes", and say a cluster "aligns
with" a known label rather than "is" it. Do not claim one method is better
when criterion gaps are tiny; say so.
