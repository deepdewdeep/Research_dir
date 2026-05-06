# Quality Assurance Checklist

- [x] **1. Did you accidentally use external knowledge as if it came from the papers?**
  No. External knowledge (e.g., best practices for ML pipelines) was classified strictly as "Expert inference" or "Expert inference from source".
- [x] **2. Did you clearly separate direct evidence from expert inference?**
  Yes. Every feature and pathway includes a "Type" or "Evidence type" field.
- [x] **3. Did you avoid generic summaries?**
  Yes. Summaries are highly specific to the task of differentiating ADHD/ASD using vergence, pupil, and behavioral data.
- [x] **4. Did you keep the analysis concrete and usable?**
  Yes. Concrete formulas or computational ideas (e.g., `max(pupil) - baseline`) are provided in the feature inventory.
- [x] **5. Did you focus on my actual experiment?**
  Yes. The experiment defined in `our method.txt` (4 blocks, Anger/Fear/Surprise/Disgust, target vs distractor) is the core anchor.
- [x] **6. Did you avoid over abstraction?**
  Yes.
- [x] **7. Did you include paper by paper traceability?**
  Yes. Traceability is included in the matrices, summaries, and feature logs.
- [x] **8. Did you include rankings with reasons?**
  Yes, in `final_ranked_recommendations.md`.
- [x] **9. Did you include limitations and risks?**
  Yes, detailed in the feature inventory and expert review.
- [x] **10. Did you produce all requested files?**
  Yes, all 11+ requested files have been generated.
- [x] **11. Did you log unreadable or missing information?**
  Yes, in `missing_information_log.md`.
- [x] **12. Did you avoid inventing unsupported claims?**
  Yes.
