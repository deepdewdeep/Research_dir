# Missing Information Log

1. **Papers that could not be read:** None. All PDF and TXT files were successfully parsed into text, though complex multi-column PDF layouts may have resulted in some fragmented text blocks.
2. **Files with extraction problems:** No critical failures, but equations and tables from the PDFs were not cleanly extracted as structured data.
3. **Missing participant details:** Dataset sizes, age distributions, and gender ratios are often buried in tables that were not cleanly extracted; thus marked as "Not reported" in the inventory. `TODO SOURCE REVIEW NEEDED` for exact demographic numbers.
4. **Missing signal details:** The exact sampling rate of the eye-tracker used in the source experiment (`our method.txt`) is not specified (e.g., 60Hz vs 300Hz), which impacts the feasibility of computing microsaccades or high-frequency vergence changes.
5. **Missing method details:** Exact hyperparameters for Random Forest and SVM models in the reviewed literature were not fully extractable.
6. **Missing validation details:** The cross-validation splitting strategy (e.g., stratified K-fold vs Leave-One-Subject-Out) was often vague in the abstracts.
7. **Any claim that could not be supported:** None. Expert inferences have been explicitly marked as such to avoid confusing them with direct claims from the papers.
