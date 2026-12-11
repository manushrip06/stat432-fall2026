---
name : K-Means Model Fitting Skill
description : Run K-means Model Fitting and then make a table explaining choices and results. Return a one page report of size 11 font. It is only invoked when a user requests the use of this skill. It is reusable across datasets and guides data preparation, fitting, evaluation, and interpretation.
---

## Steps to follow to construct report

Make sure to follow this order exactly and don't assume in any situation. Do your best to pull from the dataset and given data from user. ALWAYS follow the steps properly and NEVER miss any parts of these steps. Use the same steps on whatever dataset the user gives so the skill works across datasets

1.  First, you are going to take the given dataset and prepare the data for a k-means model fitting. This includes thinking of things like if the features are numerical vectors, if missing values need to be handled, if identifiers or known labels should be kept out of the fit, and if features need centering and scaling so distance is not dominated by one column.

2.  Next you should consider different numbers of clusters K including a small range of K values, and multiple random initializations, and a smaller K helps with a few broad groups and a larger K helps with those that split into finer groups

3.  In terms of tuning, focus on parameters such as the number of clusters K, number of random starts, etc based on the specific setting and any other parameters which you would believe would be important. Use the metric of within cluster sum of squares and other method that would be useful.

4.  Fit the chosen k-means model on the prepared data only after the settings are chosen and record the cluster assignments, the cluster means, and the settings used.

5.  For the evaluation method, use within cluster sum of squares and any combination of another method for better results which helps provide evidence for the final model.

6.  Make sure to include a good graph and summary table to showcase the justification behind the choices and decisions you made.

7.  Interpret the fit through what the different tuning parameters or settings do, the important information learned about the clusters, and means it picked based on data, etc. Finally, pick out the important numerical results based on values that help justify or showcase how separated the clusters are and what it does well. Include a summary or snapshot.

## Output

Make sure to write all the results gathered from the above steps into a 1 page report of font size 11 and make it detailed but still keep it compact enough that the reader can get a clean summary.

Make sure to format it well so it is easy to follow and understand for anyone.

## Important things to remember

NEVER exceed 1 page. Don't use known labels when fitting or choosing K.
