# Paper Relationship Map

**Conceptual relationship, not citation relationship**

### Relationship Map (Text Form)
- **Core Experimental Design:** `our method.txt` establishes the boundaries.
- **Methodological Foundation:** `Preprocessing pupil size data Guidelines and code.pdf` provides the rules for extracting valid signals from the raw data.
- **Feature Inspiration (Pupil):** `Machine learning-driven analysis of temporal pupil dynamics...pdf` and `APDX_Machine learning-driven analysis...pdf` provide the exact pupil features to extract.
- **Feature Inspiration (Vergence):** `HANS_Atypical cognitive vergence responses...pdf` provides the justification and features for Vergence, acting as a crucial differentiator between ADHD and ASD.
- **Modeling Paradigm:** `2025_Using explainable machine learning...pdf` and `Exploring early-stage orienting behavior...pdf` provide the justification for using simple, interpretable classifiers (RF, SVM) over deep learning.

### Mermaid Graph
```mermaid
graph TD
    A[our method.txt: Task Definition] --> B[Feature Extraction]
    C[Preprocessing Guidelines] --> B
    D[Pupil Dynamics Papers] --> B
    E[Vergence Paper: HANS] --> B
    B --> F[Handcrafted Feature Matrix]
    F --> G[Statistical Analysis ANOVA/t-test]
    F --> H[Simple ML Classifiers RF/SVM]
    I[Explainable ML Papers] --> H
```
