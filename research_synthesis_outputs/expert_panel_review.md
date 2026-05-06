# Expert Panel Review

### 1. Senior ADHD and ASD research consultant
- **Value most:** The use of a facial emotion recognition task (from `our method.txt`) to differentiate ADHD and ASD, as emotion processing differences are key clinical differentiators. Specifically, the findings in `Atypical Social Attention and Emotional Face Processing in Autism Spectrum Disorder.pdf` that highlight social attention deficits in ASD.
- **Reject or distrust:** Any assumption that ADHD and ASD are completely distinct in their oculomotor profiles without controlling for common comorbidities.
- **Recommend for my experiment:** Focus on the target versus distractor behavior. Children with ADHD may show more impulsive false alarms on distractors, whereas children with ASD may show atypical gaze patterns regardless of target/distractor status.
- **Warn about:** High phenotypic overlap. The `Oculomotor Function in Children and Adolescents with Autism, ADHD or Co-occurring Autism and ADHD.pdf` paper notes the complexity of co-occurring conditions.
- **Most actionable next step:** Extract block-level emotion contrast features (e.g., performance in Anger block vs Fear block) to see if ASD subjects show specific deficits in complex emotions.
- **Source traceability:** `our method.txt`, `Atypical Social Attention and Emotional Face Processing in Autism Spectrum Disorder.pdf`.

### 2. Senior psychophysiology consultant
- **Value most:** The integration of multiple physiological signals (pupil, vergence, synchrony) rather than relying on a single modality.
- **Reject or distrust:** Raw pupil size comparisons between subjects without baseline normalization, due to individual differences in baseline autonomic arousal.
- **Recommend for my experiment:** Implement strict trial-level baseline corrections (e.g., subtracting the 200ms pre-stimulus pupil size) for all event-locked pupil features.
- **Warn about:** Fatigue effects across the 4 blocks of 42 trials. Habituation will cause baseline pupil size to decrease over the session.
- **Most actionable next step:** Include a "trial number" covariate or detrend the baseline pupil size across each block.
- **Source traceability:** `Preprocessing pupil size data Guidelines and code.pdf`, expert inference based on `our method.txt`.

### 3. Senior pupil dynamics consultant
- **Value most:** The extraction of temporal pupil dynamics (latency, slope) as demonstrated in `Machine learning-driven analysis of temporal pupil dynamics for interpretable ADHD diagnosis.pdf`.
- **Reject or distrust:** Simply averaging pupil size over a 3-second trial. The temporal shape (dilation rate, peak, recovery) contains the actual cognitive load information.
- **Recommend for my experiment:** Extract event-locked pupil features: Peak Pupil Dilation (PPD), Latency to PPD, and Dilation Slope for each trial.
- **Warn about:** Luminance confounds. If the "Anger" face is darker than the "Surprise" face, the pupil will dilate due to the light reflex, not cognitive effort.
- **Most actionable next step:** Calculate the mean luminance of each stimulus image and regress it out of the pupil response before extracting PPD.
- **Source traceability:** `Preprocessing pupil size data Guidelines and code.pdf`, `APDX_Machine learning-driven analysis of temporal pupil dynamics for interpretable ADHD diagnosis.pdf`.

### 4. Senior biosignal processing consultant
- **Value most:** Clear, reproducible preprocessing pipelines for eye-tracking data, specifically blink detection and interpolation.
- **Reject or distrust:** Using spline interpolation for blinks longer than 500ms, as it can invent non-existent pupil peaks.
- **Recommend for my experiment:** Discard trials with more than 30% missing data due to blinks or track loss. Use linear interpolation for short blinks (<500ms).
- **Warn about:** High-frequency noise in vergence and gaze data caused by the 60Hz or 120Hz tracking limits.
- **Most actionable next step:** Apply a low-pass filter (e.g., 10 Hz Butterworth) to the raw pupil and vergence signals before feature extraction.
- **Source traceability:** `Preprocessing pupil size data Guidelines and code.pdf`.

### 5. Senior machine learning consultant
- **Value most:** The framing of the task as a classification problem using interpretable models like Random Forests and SVMs on handcrafted features.
- **Reject or distrust:** Using deep learning (LSTMs/CNNs) on a dataset with likely fewer than 200 subjects, as it will almost certainly overfit.
- **Recommend for my experiment:** Use Random Forest classifiers with strict nested cross-validation (grouped by subject) to evaluate feature importance and model performance.
- **Warn about:** Data leakage. Normalizing features across the entire dataset before splitting into train/test sets.
- **Most actionable next step:** Build a baseline Logistic Regression model using only behavioral features (RT, accuracy) before adding complex pupil/vergence features.
- **Source traceability:** `2025_Using explainable machine learning and eye-tracking for diagnosing autism spectrum and developmental language disorders in social attention tasks.pdf`.

### 6. Senior data science consultant
- **Value most:** The creation of a structured feature extraction matrix (trial-level and block-level).
- **Reject or distrust:** Features that have high collinearity (e.g., Pupil Amplitude and Pupil Area).
- **Recommend for my experiment:** Perform collinearity checks (e.g., Variance Inflation Factor) and drop redundant handcrafted features before passing them to simple classifiers.
- **Warn about:** Class imbalance if the number of ADHD subjects is vastly different from ASD subjects.
- **Most actionable next step:** Implement stratified group K-fold cross-validation to ensure balanced evaluation.
- **Source traceability:** Expert inference based on standard data science practices applied to the repository methodologies.

### 7. Senior statistician
- **Value most:** The proposed statistical group comparisons (ANOVA) for individual handcrafted features before throwing them into ML models.
- **Reject or distrust:** Relying solely on p-values without reporting effect sizes (e.g., Cohen's d or partial eta-squared).
- **Recommend for my experiment:** Conduct mixed-effects models (with Subject as a random effect) to analyze trial-level features, accounting for within-subject variance.
- **Warn about:** Multiple comparisons problem. Extracting 50 handcrafted features and running 50 t-tests will yield false positives.
- **Most actionable next step:** Apply False Discovery Rate (FDR) correction to all statistical group comparisons.
- **Source traceability:** `HANS_Atypical cognitive vergence responses in children with attention deficit hyperactivity disorder but not with autism spectrum disorder in a facial emotion recognition task.pdf`.

### 8. Senior mathematical modeling consultant
- **Value most:** The explicit computation of binocular coordination and vergence angles from raw 2D/3D gaze vectors.
- **Reject or distrust:** Assuming the eye-tracker's built-in vergence estimation is perfect without manual validation of the geometric gaze vectors.
- **Recommend for my experiment:** Formulate vergence mathematically as the difference in horizontal gaze angles between the left and right eyes, converted to degrees.
- **Warn about:** Head movements. If the subject moves closer to the screen, vergence angle naturally increases.
- **Most actionable next step:** Normalize vergence features by the subject's baseline vergence distance for each block.
- **Source traceability:** `HANS_Atypical cognitive vergence responses...pdf` (Expert inference on methodological constraints).

### 9. Senior clinical biomarker consultant
- **Value most:** Identifying features that map directly to known clinical deficits (e.g., vergence linking to attention allocation, or false alarms linking to impulsivity).
- **Reject or distrust:** "Black box" biomarkers that cannot be explained to a clinician.
- **Recommend for my experiment:** Prioritize the Target vs. Distractor contrast features, as they directly measure inhibitory control—a core clinical deficit in ADHD.
- **Warn about:** Biomarkers that only work in the lab setting but fail to generalize to naturalistic clinical environments.
- **Most actionable next step:** Create an interpretable decision tree using the top 3 handcrafted features to present to clinical stakeholders.
- **Source traceability:** `Eye Behaviour in a Targeting Task in Children with ADHD Linkage to a Level of Attention.pdf`.

### 10. Uncle Bob style software and research pipeline reviewer
- **Value most:** Clean, modular code for feature extraction rather than massive, monolithic scripts.
- **Reject or distrust:** Magic numbers in the code (e.g., `if time > 200:` instead of `if time > BASELINE_WINDOW_MS:`).
- **Recommend for my experiment:** Separate the pipeline into distinct modules: `extract_raw_data`, `preprocess_signals`, `compute_trial_features`, `compute_block_features`, and `train_classifiers`.
- **Warn about:** Lack of automated tests for the feature extraction math.
- **Most actionable next step:** Write unit tests for the pupil baseline correction and vergence calculation functions.
- **Source traceability:** Expert inference based on robust software engineering practices.

### 11. Devil's advocate reviewer
- **Value most:** Acknowledging the limitations of the current dataset and the possibility that eye-tracking might not provide enough discriminative power on its own.
- **Reject or distrust:** The assumption that ADHD and ASD can be perfectly separated. They share overlapping genetic and phenotypic traits.
- **Recommend for my experiment:** Establish a "dumb" baseline—how well can you classify ADHD vs ASD using just age, gender, and overall task accuracy? If complex pupil features only improve accuracy by 1%, they aren't worth the effort.
- **Warn about:** The "Clever Hans" effect. The model might learn to classify based on subtle calibration errors or screen distance differences rather than true cognitive markers.
- **Most actionable next step:** Run an embedding probing pathway just to see if the raw time-series contains signal that the handcrafted features missed, but do not rely on it as the primary result.
- **Source traceability:** Expert inference based on critical review of all provided literature.
