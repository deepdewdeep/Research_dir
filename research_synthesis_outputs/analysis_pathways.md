# Model and Analysis Pathway Synthesis

### 1. Handcrafted features plus Logistic Regression
- **What it answers:** Can linear combinations of physiological and behavioral features separate ADHD from ASD?
- **Required data:** Tabular matrix of subject-level or trial-level extracted features.
- **Suitable features:** PPD, Vergence Peak, ICV-RT, Target-Distractor Contrast.
- **Advantages:** Highly interpretable (weights indicate feature importance), low risk of overfitting.
- **Weaknesses:** Cannot capture non-linear interactions between features (e.g., if Vergence is only important when PPD is low).
- **Risk level:** Low.
- **Interpretability:** Very High.
- **Feasibility:** Very High.
- **Best use case:** Initial baseline model to establish linear separability.
- **Supported by:** `Machine learning-driven analysis of temporal pupil dynamics...pdf`.
- **Type:** Directly supported.

### 2. Handcrafted features plus Random Forest
- **What it answers:** Can non-linear interactions of handcrafted features improve classification?
- **Required data:** Tabular matrix of extracted features.
- **Suitable features:** All extracted features.
- **Advantages:** Handles non-linearities, robust to outliers, provides Feature Importance scores automatically.
- **Weaknesses:** Can overfit if tree depth is not controlled on small datasets.
- **Risk level:** Low to Medium.
- **Interpretability:** High (via Gini importance or SHAP values).
- **Feasibility:** Very High.
- **Best use case:** Primary machine learning classifier for this project.
- **Supported by:** `Machine learning-driven analysis of temporal pupil dynamics...pdf`.
- **Type:** Directly supported.

### 3. Statistical group comparison without classifier
- **What it answers:** Are individual features statistically significantly different between ADHD and ASD groups?
- **Required data:** Extracted features, group labels.
- **Suitable features:** Vergence, Pupil amplitude.
- **Advantages:** Standard accepted method in clinical literature; provides p-values and effect sizes (Cohen's d).
- **Weaknesses:** Does not assess predictive value for individual patients.
- **Risk level:** Low.
- **Interpretability:** Very High.
- **Feasibility:** Very High.
- **Best use case:** Mandatory first step before ML to validate feature engineering.
- **Supported by:** `HANS_Atypical cognitive vergence responses...pdf`.
- **Type:** Directly supported.

### 4. Embedding extraction then probing classifier
- **What it answers:** Do raw time-series embeddings contain more discriminative information than handcrafted features?
- **Required data:** Raw/preprocessed time series, a pre-trained time-series model (e.g., TS2Vec).
- **Suitable features:** Latent embeddings.
- **Advantages:** Might find hidden dynamics missed by manual engineering.
- **Weaknesses:** Highly opaque, requires large data to train or fine-tune.
- **Risk level:** High.
- **Interpretability:** Low.
- **Feasibility:** Medium.
- **Best use case:** Secondary exploratory analysis to see if handcrafted features missed anything.
- **Supported by:** `Diagnosing autism spectrum disorder based on eye tracking technology using deep learning models.pdf`.
- **Type:** Expert inference.

### 5. Gradient Boosting Classifier
- **What it answers:** Can ensemble trees handle the complex non-linear combinations of pupil and vergence features better than single models?
- **Required data:** Tabular feature matrix.
- **Suitable features:** All handcrafted features.
- **Advantages:** Often yields the highest accuracy on tabular data; robust to feature scaling.
- **Weaknesses:** Highly prone to overfitting on small sample sizes (N < 200).
- **Risk level:** High.
- **Interpretability:** Medium.
- **Feasibility:** High.
- **Best use case:** Final performance benchmark if simpler models underperform.
- **Supported by:** `2024_Auxiliary Diagnosis of Children With Attention-DeficitHyperactivity.pdf`.
- **Type:** Directly supported.

### 6. Feature selection then classifier
- **What it answers:** Which subset of features is most discriminative, and does reducing dimensionality improve test set accuracy?
- **Required data:** Full extracted feature matrix.
- **Suitable features:** All features prior to selection.
- **Advantages:** Prevents the "curse of dimensionality"; improves generalization.
- **Weaknesses:** If done incorrectly (outside the cross-validation loop), it causes data leakage.
- **Risk level:** Medium.
- **Interpretability:** High (reveals the most important features).
- **Feasibility:** High.
- **Best use case:** Standard step preceding any complex ML classifier in this project.
- **Supported by:** `2024_Auxiliary Diagnosis of Children With Attention-DeficitHyperactivity.pdf` (using RFE).
- **Type:** Directly supported.

### 7. Dimensionality reduction (PCA) then classifier
- **What it answers:** Can orthogonal linear combinations of features separate the groups?
- **Required data:** Normalized feature matrix.
- **Suitable features:** Highly correlated features (e.g., various pupil latency metrics).
- **Advantages:** Removes collinearity entirely.
- **Weaknesses:** Destroys interpretability (e.g., "Principal Component 1" is hard to explain to a clinician).
- **Risk level:** Low.
- **Interpretability:** Low.
- **Feasibility:** High.
- **Best use case:** Only if simple handcrafted features fail due to extreme collinearity.
- **Supported by:** Expert inference on handling highly correlated physiological data.
- **Type:** Expert inference.

### 8. Statistical group comparison without classifier
- **What it answers:** Are individual features statistically significantly different between ADHD and ASD groups?
- **Required data:** Extracted features, group labels.
- **Suitable features:** Vergence, Pupil amplitude.
- **Advantages:** Standard accepted method in clinical literature; provides p-values and effect sizes.
- **Weaknesses:** Does not assess predictive value for individual patients.
- **Risk level:** Low.
- **Interpretability:** Very High.
- **Feasibility:** Very High.
- **Best use case:** Mandatory first step before ML to validate feature engineering.
- **Supported by:** `HANS_Atypical cognitive vergence responses...pdf`.
- **Type:** Directly supported.

### 9. Time series model pathway
- **What it answers:** How well does an end-to-end deep learning model perform compared to our handcrafted features?
- **Required data:** Raw, baseline-corrected time series data.
- **Suitable features:** N/A (End-to-end).
- **Advantages:** Might capture unknown dynamics.
- **Weaknesses:** Not interpretable; likely to overfit small clinical datasets.
- **Risk level:** Extreme.
- **Interpretability:** Very Low.
- **Feasibility:** Medium.
- **Best use case:** Only as a comparison baseline, not as the main focus.
- **Supported by:** `Diagnosing autism spectrum disorder based on eye tracking technology using deep learning models.pdf`.
- **Type:** Directly supported conceptually.
