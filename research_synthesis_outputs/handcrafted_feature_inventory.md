# Handcrafted Feature Inventory

### 1. Pupil amplitude features
- **Feature Name:** Peak Pupil Dilation (PPD)
- **Definition:** The maximum pupil diameter relative to the pre-trial baseline during the 3s stimulus window.
- **Required input signal:** Baseline-corrected pupil diameter time series.
- **Computation idea:** `max(pupil[onset : onset + 3s]) - mean(pupil[onset - 200ms : onset])`
- **Supported by:** `Machine learning-driven analysis of temporal pupil dynamics...pdf`, `Preprocessing pupil size data...pdf`.
- **Whether it is directly used or inferred:** Directly used.
- **Expected usefulness:** High; indicates peak cognitive load or emotional arousal.
- **Expected limitations:** Sensitive to stimulus luminance differences.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** `Preprocessing pupil size data Guidelines and code.pdf`

### 2. Pupil latency features
- **Feature Name:** Latency to Peak Dilation
- **Definition:** Time elapsed from stimulus onset to reaching Peak Pupil Dilation.
- **Required input signal:** Pupil diameter time series.
- **Computation idea:** `argmax(pupil[onset : onset + 3s])`
- **Supported by:** `Machine learning-driven analysis of temporal pupil dynamics...pdf`.
- **Whether it is directly used or inferred:** Directly used.
- **Expected usefulness:** High; measures speed of emotional/cognitive processing.
- **Expected limitations:** Can be noisy if the pupil response is flat or multi-modal.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** `Machine learning-driven analysis of temporal pupil dynamics...pdf`

### 3. Pupil slope and recovery features
- **Feature Name:** Dilation Slope
- **Definition:** The rate of pupil dilation from stimulus onset to peak.
- **Required input signal:** Pupil diameter time series.
- **Computation idea:** `(PPD - Baseline) / Latency_to_Peak`
- **Supported by:** `Machine learning-driven analysis of temporal pupil dynamics...pdf`.
- **Whether it is directly used or inferred:** Directly used.
- **Expected usefulness:** Medium; captures the intensity of the initial autonomic response.
- **Expected limitations:** Highly sensitive to noise in peak detection.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** `Machine learning-driven analysis of temporal pupil dynamics...pdf`

### 4. Pupil variability features
- **Feature Name:** Trial Pupil Variance
- **Definition:** The variance of the pupil signal within a single 3s trial.
- **Required input signal:** Pupil diameter time series.
- **Computation idea:** `var(pupil[onset : onset + 3s])`
- **Supported by:** Expert inference based on general time-series analysis principles.
- **Whether it is directly used or inferred:** Expert inference.
- **Expected usefulness:** Medium; could capture lack of sustained attention in ADHD.
- **Expected limitations:** May capture residual blink artifacts rather than true physiological variance.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** Expert inference.

### 5. Event locked pupil features
- **Feature Name:** Early Orienting Response Area
- **Definition:** The area under the curve of the pupil response in the first 500ms post-stimulus.
- **Required input signal:** Baseline-corrected pupil diameter time series.
- **Computation idea:** `integral(pupil[onset : onset + 500ms])`
- **Supported by:** `Exploring early-stage orienting behavior using an eye tracker for attention deficit hyperactivity disorder classification.pdf`.
- **Whether it is directly used or inferred:** Directly used.
- **Expected usefulness:** High; targets early, involuntary attentional capture before conscious processing.
- **Expected limitations:** Signal changes in the first 500ms are very small.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** `Exploring early-stage orienting behavior...pdf`

### 6. Trial level pupil features
- **Feature Name:** Sustained Attention Amplitude
- **Definition:** Mean pupil diameter during the late phase of the trial (e.g., 2000ms to 3000ms).
- **Required input signal:** Baseline-corrected pupil diameter time series.
- **Computation idea:** `mean(pupil[onset + 2000ms : onset + 3000ms])`
- **Supported by:** Expert inference on sustained attention deficits in ADHD.
- **Whether it is directly used or inferred:** Expert inference.
- **Expected usefulness:** High; differentiates initial reaction from sustained processing.
- **Expected limitations:** Subject may have looked away from the screen by this time.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** Expert inference.

### 7. Block level pupil features
- **Feature Name:** Block Baseline Decay
- **Definition:** The slope of the pre-trial baseline pupil sizes across the 42 trials within a block.
- **Required input signal:** Pre-trial baseline pupil values (array of length 42).
- **Computation idea:** Linear regression slope of `baselines` vs `trial_number`.
- **Supported by:** Expert inference on fatigue/habituation effects.
- **Whether it is directly used or inferred:** Expert inference.
- **Expected usefulness:** Medium; measures fatigue and loss of task engagement, prominent in ADHD.
- **Expected limitations:** Confounded by room lighting changes.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** Expert inference.

### 8. Vergence features
- **Feature Name:** Peak Vergence Angle
- **Definition:** The maximum difference between left and right eye horizontal gaze positions during the trial.
- **Required input signal:** Binocular horizontal gaze coordinates (or raw vergence angle).
- **Computation idea:** `max(left_x - right_x)` normalized to baseline vergence.
- **Supported by:** `HANS_Atypical cognitive vergence responses...pdf`.
- **Whether it is directly used or inferred:** Directly used.
- **Expected usefulness:** Extremely High; specifically identified as differentiating ADHD from ASD.
- **Expected limitations:** Requires highly accurate and stable binocular calibration.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** `HANS_Atypical cognitive vergence responses...pdf`

### 9. Binocular coordination features
- **Feature Name:** Conjugate Error Variance
- **Definition:** The variance of the difference between left and right eye velocities.
- **Required input signal:** Binocular horizontal and vertical gaze coordinates.
- **Computation idea:** `var(velocity_left - velocity_right)`
- **Supported by:** `Oculomotor Function in Children and Adolescents with Autism, ADHD...pdf`.
- **Whether it is directly used or inferred:** Directly used.
- **Expected usefulness:** High; measures basic oculomotor control deficits.
- **Expected limitations:** Sensitive to tracking noise and eye-tracker sampling rate.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** `Oculomotor Function in Children and Adolescents...pdf`

### 10. Eye synchrony features
- **Feature Name:** Pupillary Synchrony Cross-Correlation
- **Definition:** Pearson correlation between left and right pupil diameters over the trial.
- **Required input signal:** Left and right pupil diameter time series.
- **Computation idea:** `corr(left_pupil, right_pupil)`
- **Supported by:** Expert inference based on binocular coordination literature.
- **Whether it is directly used or inferred:** Expert inference.
- **Expected usefulness:** Medium; differences in autonomic innervation to the eyes are rare but possible.
- **Expected limitations:** Usually >0.95; small deviations might be artifactual.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** Expert inference.

### 11. Gaze coordination features
- **Feature Name:** Target Dwell Time
- **Definition:** Total time spent fixating on the face region of the image during the 3s trial.
- **Required input signal:** Gaze coordinates and stimulus Area of Interest (AOI).
- **Computation idea:** `sum(duration(fixations_in_AOI))`
- **Supported by:** `Atypical Social Attention and Emotional Face Processing in Autism Spectrum Disorder.pdf`.
- **Whether it is directly used or inferred:** Directly used.
- **Expected usefulness:** High; ASD subjects typically show reduced dwell time on core facial features.
- **Expected limitations:** Requires defining AOIs for every stimulus image.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** `Atypical Social Attention and Emotional Face Processing in Autism Spectrum Disorder.pdf`

### 12. Reaction time features
- **Feature Name:** Intra-individual Coefficient of Variation of RT (ICV-RT)
- **Definition:** The variability of a subject's reaction time across target trials.
- **Required input signal:** Reaction times for target trials.
- **Computation idea:** `std(RTs) / mean(RTs)`
- **Supported by:** `Eye Behaviour in a Targeting Task in Children with ADHD...pdf`.
- **Whether it is directly used or inferred:** Directly used.
- **Expected usefulness:** Very High; robust, classic behavioral biomarker for ADHD.
- **Expected limitations:** Requires enough successful target hits to calculate variance.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** `Eye Behaviour in a Targeting Task...pdf`

### 13. Accuracy and error features
- **Feature Name:** Distractor False Alarm Rate
- **Definition:** The percentage of distractor trials where the subject incorrectly responded.
- **Required input signal:** Behavioral response logs.
- **Computation idea:** `sum(responses_on_distractors) / num_distractor_trials`
- **Supported by:** `our method.txt`.
- **Whether it is directly used or inferred:** Expert inference based on experimental design.
- **Expected usefulness:** High; measures impulsivity and inhibitory control.
- **Expected limitations:** Rate may be zero for high-performing subjects.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** `our method.txt`

### 14. Target versus distractor contrast features
- **Feature Name:** Target-Distractor PPD Difference
- **Definition:** Difference in average peak pupil dilation between target and distractor trials.
- **Required input signal:** Extracted PPD for all trials.
- **Computation idea:** `mean(PPD_target) - mean(PPD_distractor)`
- **Supported by:** `our method.txt`.
- **Whether it is directly used or inferred:** Expert inference based on experimental design.
- **Expected usefulness:** Very High; captures specific physiological allocation of attention to targets.
- **Expected limitations:** Assumes clean physiological data across both condition types.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** `our method.txt`

### 15. Emotion block contrast features
- **Feature Name:** Anger vs Fear Accuracy Difference
- **Definition:** Difference in behavioral accuracy between the Anger block and Fear block.
- **Required input signal:** Block-level accuracy metrics.
- **Computation idea:** `accuracy_anger_block - accuracy_fear_block`
- **Supported by:** `our method.txt`, `Atypical Social Attention and Emotional Face Processing in Autism Spectrum Disorder.pdf`.
- **Whether it is directly used or inferred:** Expert inference based on task design.
- **Expected usefulness:** High; ASD subjects may show specific deficits for certain complex emotions.
- **Expected limitations:** Susceptible to block order effects if not properly randomized.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** `our method.txt`

### 16. Subject level variability features
- **Feature Name:** Inter-block PPD Variance
- **Definition:** The variance of the subject's average PPD across the 4 different emotion blocks.
- **Required input signal:** Block-average PPDs.
- **Computation idea:** `var([mean_PPD_block1, mean_PPD_block2, mean_PPD_block3, mean_PPD_block4])`
- **Supported by:** Expert inference.
- **Whether it is directly used or inferred:** Expert inference.
- **Expected usefulness:** Medium; captures overall physiological stability across varying task demands.
- **Expected limitations:** Only 4 data points per subject for variance calculation.
- **Suitable for simple classifiers:** Yes.
- **Suitable for statistical testing:** Yes.
- **Traceability source:** Expert inference.

### 17. Group level comparison features
- **Feature Name:** Group Mean Vergence Latency
- **Definition:** The average time to peak vergence compared between diagnostic groups.
- **Required input signal:** Extracted vergence latencies across all subjects.
- **Computation idea:** Statistical comparison (e.g., ANOVA) of `latency` grouped by `diagnosis`.
- **Supported by:** `HANS_Atypical cognitive vergence responses...pdf`.
- **Whether it is directly used or inferred:** Directly used.
- **Expected usefulness:** Essential for establishing baseline differences before ML.
- **Expected limitations:** Not a feature for an ML classifier, but a statistical metric.
- **Suitable for simple classifiers:** No (it is a group-level stat, not subject-level feature).
- **Suitable for statistical testing:** Yes.
- **Traceability source:** `HANS_Atypical cognitive vergence responses...pdf`
