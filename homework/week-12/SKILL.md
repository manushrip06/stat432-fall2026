---
name: explore-clustering
description: Compare clustering methods and produce a one-page report. Use only when explicitly invoked.
disable-model-invocation: true
---

# Explore Clustering

## Required inputs
- Obtain the dataset path, observation unit, feature columns, and identifiers.
- Obtain optional known class labels for external evaluation only.
- Keep dataset-specific names, dimensions, and results outside this skill.
- Treat rows as observations and preserve their identifier mapping.
- Exclude identifiers and known labels from all fitting and model selection.
- Record random seeds, software versions, and settings for reproducibility.

## Preprocessing
- Check dimensions, numeric types, missing values, duplicates, and outliers.
- Handle missing or nonfinite values with a documented, justified approach.
- Remove constant features and document any excluded observations.
- Choose transformations, centering, and scaling appropriate to the data.
- Avoid automatically transforming data that are already transformed.
- For high-dimensional data, consider PCA without whitening.
- Compare a small grid of retained-variance thresholds and original features.
- Never use known labels to select features or PCA components.
- Treat dimension reduction as preprocessing, not a clustering algorithm.

## Algorithms and tuning
- Actually fit at least three distinct clustering algorithms.
- Include K-means, agglomerative hierarchical, and spectral clustering.
- If one is infeasible, explain why and fit a distinct alternative.
- For K-means, use at least 50 initializations per candidate setting.
- For hierarchical clustering, compare Ward and average linkage.
- Use Euclidean distance with Ward; justify other distance choices.
- For spectral clustering, tune neighborhood size or RBF bandwidth.
- Inspect spectral graph connectivity and avoid artificial fragmentation.
- Explore cluster counts from 2 through min(10, floor(n/2)).
- Narrow that range only with a documented justification.
- Define modest tuning grids and selection criteria before inspecting results.

## Comparison and selection
- Compare silhouette scores using a common feature space and distance.
- Do not directly rank scores calculated using incompatible distances.
- Assess stability with at least 30 repeated 80% subsamples.
- Refit preprocessing and clustering separately within each subsample.
- Compare overlapping observations using adjusted Rand index.
- Summarize stability and inspect cluster sizes, singletons, and outliers.
- Check sensitivity to preprocessing, retained dimensions, and tuning.
- Select using separation, stability, interpretability, and robustness jointly.
- For close contenders, prefer fewer clusters and simpler settings.
- Freeze one method, preprocessing pipeline, parameter setting, and count.
- Refit the selected solution to all observations.
- If all solutions are weak, explicitly describe the clustering as exploratory.
- Only afterward compare selected clusters with optional known labels.
- Use adjusted Rand index; never retune to improve label agreement.

## Visualization and report
- Present clustering results from ONLY ONE selected method.
- Show a PCA scatterplot colored by selected cluster, with cluster sizes.
- Label axes with explained variance and note projection limitations.
- Interpret major patterns without unsupported causal or domain claims.
- Briefly name other methods considered and justify the final selection.
- Do not show their assignments, plots, cluster summaries, or result tables.
- Limit the report to ONE PRINTED PAGE, including all text, figures, and tables.
- Include preprocessing, selection rationale, findings, and key limitations.
- Render and verify exactly one readable page; keep code and logs separate.