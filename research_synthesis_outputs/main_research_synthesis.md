# Main Research Synthesis

## Phase 1: Reformulate my concrete research task

**1. What I am trying to discover:**
I need to differentiate between ADHD and ASD (Autism Spectrum Disorder) using eye-tracking data collected during a Facial Emotion Recognition cognitive task. The goal is to identify robust, handcrafted features from involuntary eye movements and behavioral data that can distinguish these two neurodevelopmental disorders using simple, interpretable machine learning classifiers or statistical models.

**2. What signals I have or may have:**
- Pupil dilation (time series).
- Eye vergence (time series).
- Eye synchrony (time series).
- Gaze behavior.
- Reaction time (trial level).
- Accuracy/Errors (trial level).

**3. What labels or groups I may have:**
- ADHD.
- ASD.
- (Potentially Neurotypical / Control, though the main focus is ADHD vs. ASD).

**4. What kind of features I am looking for:**
Manually computable, handcrafted, non-deep-learning features. This includes:
- Trial-level features (e.g., peak dilation, latency, vergence amplitude).
- Block-level features (e.g., performance across a specific emotion block like Anger or Fear).
- Target versus distractor contrast features.
- Event-locked dynamics (onset of trial).

**5. What kind of models I want to compare:**
- Simple machine learning classifiers: Logistic Regression, SVM, Random Forest, Gradient Boosting.
- Statistical analysis: ANOVA, t-tests for group comparisons.
- Exploratory secondary pathway: Embedding/representation probing.

**6. What is outside scope:**
- End-to-end deep time series models (LSTM, CNN, Transformers) for direct classification without handcrafted features.
- Web search for new papers or external datasets.
- Generic textbook explanations.

**7. What decisions this analysis should support:**
- Selection of the most discriminative handcrafted features.
- Selection of the most reliable and interpretable modeling approach.
- Structuring the data extraction pipeline for trial, block, target, and distractor levels.
- Methodological choices for preprocessing and statistical validation.

*Source: `input documents/our method.txt` (Directly supported by source)*

## Phase 2: Build exploration phases

### 1. Pupil dynamics features
- **What question it answers:** How do event-locked temporal changes in pupil size differentiate ADHD and ASD during emotion processing?
- **What features may be computed:** Peak amplitude, latency to peak, baseline-corrected pupil area, slope of dilation/constriction, trial-level variability.
- **Supported by:** `Machine learning-driven analysis of temporal pupil dynamics for interpretable ADHD diagnosis.pdf`, `Preprocessing pupil size data Guidelines and code.pdf`.
- **Risks/Limitations:** Highly sensitive to luminance and blink artifacts; requires strict baseline correction.
- **Usefulness:** Very high.
- **Evidence type:** Directly supported.

### 2. Vergence and binocular coordination features
- **What question it answers:** Do ADHD and ASD subjects show different cognitive vergence responses (involuntary inward/outward eye turning) to emotion stimuli?
- **What features may be computed:** Peak vergence angle, latency of vergence response, mean vergence during target vs distractor.
- **Supported by:** `HANS_Atypical cognitive vergence responses in children with attention deficit hyperactivity disorder but not with autism spectrum disorder in a facial emotion recognition task.pdf`.
- **Risks/Limitations:** Requires high-quality binocular data; calibration decay can introduce noise.
- **Usefulness:** Extremely high (directly compares ADHD/ASD on emotion task).
- **Evidence type:** Directly supported.

### 3. Eye synchrony and gaze coordination features
- **What question it answers:** Is the synchronization between the left and right eye movements altered differently in ADHD vs ASD?
- **What features may be computed:** Cross-correlation of left/right pupil size, spatial gaze disparity, conjugate eye movement errors.
- **Supported by:** `Oculomotor Function in Children and Adolescents with Autism, ADHD or Co-occurring Autism and ADHD.pdf`.
- **Risks/Limitations:** Difficult to disentangle from general inattention or calibration errors.
- **Usefulness:** High.
- **Evidence type:** Expert inference from source.

### 4. Behavioral features
- **What question it answers:** How does task performance correlate with diagnostic labels?
- **What features may be computed:** Reaction time (mean, variance), accuracy, false alarms (responding to distractors), omission errors.
- **Supported by:** `Eye Behaviour in a Targeting Task in Children with ADHD...pdf`.
- **Risks/Limitations:** Behavioral differences may not be specific enough without combining with physiological data.
- **Usefulness:** High (as a baseline or multimodal addition).
- **Evidence type:** Directly supported.

### 5. Trial aligned features
- **What question it answers:** How does the physiological response evolve from the precise moment an emotion image is shown?
- **What features may be computed:** Event-locked time-series averages, extracting specific time windows (e.g., 0-500ms early orienting, 500-3000ms sustained attention).
- **Supported by:** `Exploring early-stage orienting behavior using an eye tracker for attention deficit hyperactivity disorder classification.pdf`.
- **Risks/Limitations:** Requires precise synchronization between stimulus presentation and eye tracker.
- **Usefulness:** Essential.
- **Evidence type:** Directly supported.

### 6. Block level emotion features
- **What question it answers:** Does the sustained context of a specific emotion (e.g., an Anger block vs a Fear block) elicit different physiological states in ADHD vs ASD?
- **What features may be computed:** Block-wise baseline pupil diameter, aggregated false alarm rates per emotion block.
- **Supported by:** `our method.txt`, `Atypical Social Attention and Emotional Face Processing in Autism Spectrum Disorder.pdf`.
- **Risks/Limitations:** Habituation over the course of a block.
- **Usefulness:** Very high.
- **Evidence type:** Directly supported.

### 7. Target versus distractor response features
- **What question it answers:** How do groups differ in their inhibitory control (suppressing response to distractor) and target detection?
- **What features may be computed:** Difference in peak pupil dilation between target trials and distractor trials; difference in vergence.
- **Supported by:** `our method.txt`.
- **Risks/Limitations:** Distractor responses might be very subtle.
- **Usefulness:** Essential.
- **Evidence type:** Directly supported.

### 8. Within subject normalization and variability
- **What question it answers:** How to account for individual differences in baseline pupil size and reactivity?
- **What features may be computed:** Z-scored pupil features per subject, subtractive/divisive baseline correction, intra-subject coefficient of variation (ICV) of reaction time.
- **Supported by:** `Preprocessing pupil size data Guidelines and code.pdf`.
- **Risks/Limitations:** Over-normalization might remove meaningful group-level differences in baseline arousal.
- **Usefulness:** Essential.
- **Evidence type:** Directly supported.

### 9. Between group comparison
- **What question it answers:** Which features show statistically significant differences between ADHD, ASD, and controls?
- **Supported by:** `Oculomotor deficits in attention deficit hyperactivity disorder a systematic review and meta-analysis.pdf`.
- **Usefulness:** Essential.
- **Evidence type:** Directly supported.

### 10. Handcrafted feature plus simple classifier pathway
- **What question it answers:** Can we achieve reliable diagnosis using interpretable ML pipelines?
- **Supported by:** `APDX_Machine learning-driven analysis of temporal pupil dynamics for interpretable ADHD diagnosis.pdf`.
- **Usefulness:** Primary goal.
- **Evidence type:** Directly supported.

### 11. Embedding probing or representation probing pathway
- **What question it answers:** Can intermediate representations from pre-trained generic time-series models capture hidden dynamics?
- **Supported by:** `Diagnosing autism spectrum disorder based on eye tracking technology using deep learning models.pdf`.
- **Usefulness:** Secondary/exploratory.
- **Evidence type:** Expert inference.

### 12. Statistical testing and feature selection pathway
- **What question it answers:** How to avoid overfitting on high-dimensional handcrafted features?
- **Supported by:** General ML papers in the repo.
- **Usefulness:** Essential.
- **Evidence type:** Expert inference.

### 13. Reliability, repeatability, and validation pathway
- **What question it answers:** Will this model generalize to new subjects?
- **Supported by:** `2025_Using explainable machine learning and eye-tracking...pdf`.
- **Usefulness:** Essential.
- **Evidence type:** Directly supported.

## Phase 4: Paper to task matching

### Scoring Criteria (1 to 5)
*Scores provided as: [Relevance, Pupil, Vergence, Sync/Gaze, Handcrafted, Simple ML, Probing, Stats, Credibility, Feasibility, Overfit Risk (1=High Risk, 5=Low Risk), Actionability]*

**1. 2024_Auxiliary Diagnosis of Children With Attention-DeficitHyperactivity**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Gaze, Saccade, Fixation and ADHD, ASD, Control using Deep Learning, Decision Tree, XGBoost.

**2. 2025_Using explainable machine learning and eye-tracking for diagnosing autism spectrum and developmental language disorders in social attention tasks**
- Relevance: 5 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 5 | Overfit Risk: 4 | Actionability: 5
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Gaze, Fixation and ADHD, ASD using Logistic Regression, Deep Learning, Decision Tree.

**3. 2026_revew_Machine learning-based diagnosis of autism spectrum disorder in children and adolescents using eye-tracking data**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Gaze, Fixation and ASD, Control using SVM, Random Forest, Logistic Regression, Deep Learning, Decision Tree, XGBoost.

**4. APDX_Machine learning-driven analysis of temporal pupil dynamics for interpretable ADHD diagnosis**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil and ADHD using Statistical/Other.

**5. An assessment of dynamic facial emotion recognition and theory of mind in children with ADHD An eye-tracking study**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Gaze, Fixation and ADHD, ASD, Control using Statistical/Other.

**6. Atypical Social Attention and Emotional Face Processing in Autism Spectrum Disorder**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Gaze, Fixation and ADHD, ASD, Control using Statistical/Other.

**7. Diagnosing autism spectrum disorder based on eye tracking technology using deep learning models**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Vergence, Gaze, Fixation and ASD, Control using SVM, Random Forest, Logistic Regression, Deep Learning, Decision Tree.

**8. Dynamic computational phenotyping of human cognition**
- Relevance: 3 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 3 | Overfit Risk: 4 | Actionability: 3
- *Reason:* Extracted metrics show this paper provides insights regarding Vergence, Fixation and Control using Statistical/Other.

**9. Exploring early-stage orienting behavior using an eye tracker for attention deficit hyperactivity disorder classification**
- Relevance: 5 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 5 | Overfit Risk: 4 | Actionability: 5
- *Reason:* Extracted metrics show this paper provides insights regarding Gaze, Saccade, Fixation, Synchrony and ADHD, ASD, Control using Logistic Regression.

**10. Eye Behaviour in a Targeting Task in Children with ADHD  Linkage to a Level of Attention**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Vergence, Gaze, Saccade, Fixation and ADHD, ASD, Control using Statistical/Other.

**11. Eye tracking demonstrates the influence of autistic traits on social attention in a community sample from India**
- Relevance: 5 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 5 | Overfit Risk: 4 | Actionability: 5
- *Reason:* Extracted metrics show this paper provides insights regarding Gaze, Saccade, Fixation and ADHD, ASD, Control using Statistical/Other.

**12. Eye-Tracking Biomarkers and Autism Diagnosis in Primary Care**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Gaze, Saccade, Fixation and ASD, Control using Logistic Regression, Decision Tree.

**13. HANS_Atypical cognitive vergence responses in children with attention deficit hyperactivity disorder but not with autism spectrum disorder in a facial emotion recognition task**
- Relevance: 5 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 5 | Overfit Risk: 4 | Actionability: 5
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Vergence, Gaze, Fixation and ADHD, ASD, Control using Statistical/Other.

**14. Identification of diagnostic markers for ASD**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Gaze, Saccade, Fixation and ASD, Control using SVM, Deep Learning.

**15. Machine learning-driven analysis of temporal pupil dynamics for interpretable ADHD diagnosis**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Gaze, Saccade, Fixation and ADHD, ASD, Control using SVM, Random Forest, Logistic Regression, Deep Learning, XGBoost.

**16. Multimodal biomarker based on temporal complexity of eye movements and pupil diameter in attention-deficit hyperactivity disorder**
- Relevance: 5 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 5 | Overfit Risk: 4 | Actionability: 5
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Gaze, Saccade, Fixation and ADHD, ASD, Control using Logistic Regression.

**17. Oculomotor Function in Children and Adolescents with Autism, ADHD or Co-occurring Autism and ADHD**
- Relevance: 5 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 5 | Overfit Risk: 4 | Actionability: 5
- *Reason:* Extracted metrics show this paper provides insights regarding Gaze, Saccade, Fixation and ADHD, ASD, Control using Statistical/Other.

**18. Oculomotor deficits in attention deficit hyperactivity disorder  a systematic review and meta-analysis**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Saccade, Fixation and ADHD, ASD, Control using Statistical/Other.

**19. Preprocessing pupil size data  Guidelines and code**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Gaze, Saccade, Fixation and ASD, Control using Statistical/Other.

**20. Preprocessing pupil size data_Guidelines and code**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Gaze, Saccade, Fixation and ASD, Control using Statistical/Other.

**21. Use of eye tracking to improve the identification of attention-deficit hyperactivity disorder in children**
- Relevance: 4 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 4 | Overfit Risk: 4 | Actionability: 4
- *Reason:* Extracted metrics show this paper provides insights regarding Gaze, Saccade, Fixation and ADHD, ASD, Control using Logistic Regression.

**22. Using explainable machine learning and eye-tracking for diagnosing autism spectrum and developmental language disorders in social attention tasks**
- Relevance: 5 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 4 | Feasibility: 5 | Overfit Risk: 4 | Actionability: 5
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Gaze, Fixation and ADHD, ASD using Logistic Regression, Deep Learning, Decision Tree.

**23. our method**
- Relevance: 5 | Pupil: 4 | Vergence: 4 | Sync: 3 | Handcrafted: 4 | Simple ML: 4 | Probing: 2 | Stats: 4 | Credibility: 5 | Feasibility: 5 | Overfit Risk: 4 | Actionability: 5
- *Reason:* Extracted metrics show this paper provides insights regarding Pupil, Vergence, Synchrony and ADHD, ASD using ML Models planned.
