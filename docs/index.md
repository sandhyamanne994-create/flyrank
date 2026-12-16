# Can Machine Learning Help Prioritize Content Pages for a Refresh?

**FlyRank ML Internship Capstone — Machine Learning Track**

## Abstract

This study explores whether transparent baseline rules and machine learning can support content refresh prioritization using anonymized FlyRank ML Internship data. A baseline analysis inspected 155 content records and identified 8 records for human refresh review, while a separate machine learning experiment used 30,000 records to train and evaluate a Random Forest classifier. On a client-grouped test set, the Random Forest achieved an F1-score of 0.586 and ROC-AUC of 0.589, compared with an F1-score of 0.260 for the 90-day staleness baseline evaluated on the same test records. The findings suggest that combining content characteristics and performance signals may help prioritize manual review, although model discrimination was limited and temporal leakage could not be fully ruled out. These results are preliminary decision-support evidence and do not demonstrate that content refreshes cause improvements in Google rankings.

## Introduction and Problem Statement

Content teams often manage many pages that may require review, but deciding which pages deserve attention can be difficult. Older content, changes in search visibility and engagement signals may help identify pages for further investigation.

This capstone investigates whether a transparent update-age baseline and a Random Forest classifier can support content review prioritization using anonymized FlyRank ML Internship data.

The research focuses on identifying content records with declining trends and prioritizing older content for human review. It does not attempt to predict Google's ranking algorithm or prove that refreshing a page causes better search performance.

The intended users are content strategists and SEO reviewers who need evidence-based signals to organize manual content reviews. Final decisions remain with human reviewers.

## 1. Research Question

Can a transparent baseline and a machine learning model identify and rank content pages that may need a refresh?

The goal is to support content review decisions by prioritizing pages using historical data signals.

The Random Forest is compared with a 90-day staleness baseline on the same held-out client-grouped test set. A separate 155-record baseline analysis is used to produce refresh-review recommendations. These are distinct analyses and should not be interpreted as one shared evaluation.

The results will be treated as decision support, not proof of Google ranking changes or causal refresh impact.

## 2. Data

This project used anonymized FlyRank ML Internship data for two related analyses.

For the machine learning experiment, I used a dataset containing 30,000 records and 44 columns. The target label was derived from `trend_direction`: records marked as "down" were labelled as declining, while the remaining categories were labelled as non-declining. The dataset contained 16,262 declining records and 13,738 non-declining records.

For the transparent baseline analysis, I inspected the first 1,000 query rows from the warehouse query dataset and matched the available records to content metadata. This produced 155 content records for the baseline review. The inspected query windows ranged from 2 April 2026 to 30 June 2026.

The machine learning experiment used a client-grouped split, with 25 clients in training and 7 clients in testing. The baseline analysis was a separate, smaller content sample and should not be treated as the same evaluation population as the model experiment.

Some fields contained missing values, including word count, main intent and competition level. Missing values were handled through the model preprocessing pipeline. Private identifiers, client names, domains, URLs and raw private queries are excluded from the public report.

The exact temporal relationship between all input features and the target reporting window could not be fully verified. This is documented as a limitation.

## 3. Methodology

Two approaches were used to investigate content refresh prioritization.

**Baseline analysis:** A transparent staleness score was calculated using days since the last content update. Records with an update age of 90 days or more were flagged for human refresh review. Records with missing or invalid date evidence were not treated as confirmed stale content.

**Machine learning model:** A Random Forest Classifier was trained to identify records labelled as declining based on `trend_direction`. Six numeric features and three categorical features were used. Numeric missing values were imputed using the median, while categorical missing values were imputed using the most frequent value and one-hot encoded.

**Validation design:** The model used an 80/20 client-grouped split with `GroupShuffleSplit` and `random_state=42`. The training set contained 23,837 records from 25 clients, and the test set contained 6,163 records from 7 clients.

Within the machine learning experiment, the Random Forest and the 90-day staleness baseline were evaluated on the same held-out test records.

**Leakage and data checks:** Direct use of the target column or `trend_pct` as a model feature was avoided. Missing values were inspected. However, the temporal relationship between all features and the target reporting window could not be fully verified.

The analysis is intended for decision support and human review, not automatic publishing or claims about Google ranking changes.

## 4. Results: Model vs Baseline

Two related but distinct evaluations are reported. The 155-record content refresh baseline analysis produces action counts, not model metrics. Separately, within the 30,000-record machine learning experiment, the Random Forest is compared against the 90-day staleness rule on the same held-out client-grouped test set. Only this second comparison is a same-sample metric comparison.

**Baseline content review analysis**

Of the 155 content records reviewed, 8 were flagged for refresh review and 147 were assigned to monitoring. The refresh-review group represented 5.16% of the inspected records. The highest-ranked candidates had update ages between 125 and 222 days.

**Machine learning experiment**

On a held-out client-grouped test set of 6,163 records, the results were:

| Method | Precision | Recall | F1-score |
|---|---:|---:|---:|
| 90-day staleness baseline | 0.466 | 0.180 | 0.260 |
| Random Forest | 0.576 | 0.596 | 0.586 |

The Random Forest achieved a higher F1-score than the baseline on this particular test split. Its ROC-AUC was 0.589, indicating limited class separation.

These results are directional and limited to the inspected samples and validation design. They do not establish that refreshing content improves Google rankings.

## 5. Limitations

This analysis has several important limitations.

1. **Limited baseline sample:** The baseline analysis used 155 content records matched from the first 1,000 inspected query rows. It may not represent the complete warehouse dataset.
2. **Separate evaluation datasets:** The baseline action-count analysis and the machine learning experiment used different datasets and validation approaches. Their action counts should not be interpreted as model metrics.
3. **Limited model discrimination:** The Random Forest achieved an F1-score of 0.586, but its ROC-AUC of 0.589 indicates limited ability to distinguish declining from non-declining records.
4. **Potential temporal leakage:** Direct target-column overlap was avoided, but the timing relationship between input features and the target reporting window has not been fully verified.
5. **Missing and incomplete data:** Several fields contained missing values, and some baseline records lacked reliable optimization-date evidence.
6. **Limited generalization:** The model evaluation used one client-grouped split with seven held-out clients. Performance may vary across other clients and time periods.
7. **No causal evidence:** The analysis cannot prove that a content refresh will improve search performance or change Google rankings.

All recommendations should be reviewed by a human before action. The model is experimental and is not ready for automated content decisions.

## 6. Ranked Recommendations

The baseline analysis identified 8 content records for refresh review out of 155 inspected records. These records had update ages of 125 to 222 days and should be prioritized for manual review.

**Recommended action priority:**

1. **Review the oldest content first:** Begin with records showing update ages of 222 days, followed by records showing 125 days.
2. **Verify content accuracy:** Check whether information, facts, examples and references are outdated.
3. **Check search intent and performance:** Review recent impressions, clicks and average position before deciding whether an update is appropriate.
4. **Confirm optimization history:** Verify whether the page was optimized recently. Missing optimization-date evidence should reduce confidence.
5. **Monitor rather than automatically refresh:** Records without sufficient evidence should remain under monitoring until a reviewer can verify their status.

The Random Forest results suggest that combining content performance and content characteristics may help identify declining records. However, its limited ROC-AUC and the unresolved temporal validation questions mean that its predictions should be used only as additional review signals.

No page should be automatically refreshed, deleted, republished or modified based only on a model score. Final decisions require human review.

## 7. Analysis Artifacts

The executed analysis notebooks generated the following artifacts:

- Baseline monitoring summary covering 155 inspected records, including 8 refresh-review records and 147 monitoring records.
- Baseline action distribution chart.
- Model evaluation metrics comparing the 90-day staleness baseline and Random Forest on the same held-out client-grouped test set.
- Random Forest confusion matrix.
- Random Forest feature importance results.

The baseline summary and chart are aggregate outputs. Individual content identifiers, client identifiers, private queries and URLs are not included in this report.

The artifacts should be checked for privacy and reproducibility before publication. The baseline and model results come from separate analyses and must be presented separately.

## 8. Reproducibility

The analysis notebooks and supporting project files are available in the public GitHub repository:

[FlyRank Capstone GitHub Repository](https://github.com/sandhyamanne994-create/flyrank)

Key notebooks include:

- `work/notebooks/w04_baseline_score.ipynb` — baseline scoring and content review analysis.
- `work/notebooks/w05_model.ipynb` — Random Forest training and evaluation.
- `work/notebooks/w06_validation_audit.ipynb` — validation and leakage audit.
- `work/notebooks/w07_action_playbook.ipynb` — ranked action recommendations.
- `work/notebooks/capstone.ipynb` — capstone report and demonstration materials.

The machine learning experiment used an 80/20 client-grouped split with `random_state=42`. The Random Forest pipeline used median imputation for numeric features, most-frequent imputation and one-hot encoding for categorical features, and a Random Forest classifier with 200 trees.

The reported results are based on the executed notebooks and the documented dataset. Reproduction may require access to the permitted dataset release and the Python dependencies listed in the repository.

Public outputs should contain aggregate metrics and charts only. Pseudonymous identifiers and row-level data should not be included in the published paper.

## 9. Acknowledgments & Data Credit

This project was completed as part of the FlyRank ML Internship.

The analysis uses anonymized data provided for the internship project. The work acknowledges the FlyRank platform and its learning resources.

**Data credit:** Built on the FlyRank ML Internship dataset. [FlyRank](https://flyrank.ai)

The findings and interpretations in this report are the author's own analysis. They should be treated as preliminary research and not as official claims about Google's ranking systems or the impact of content refreshes.
