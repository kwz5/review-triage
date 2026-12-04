## Experiment 1 — Baseline Prompt (v1)

### Objective
Evaluate whether Gemini can reliably classify Spotify app reviews into predefined issue categories and assign appropriate severity scores.

### Experimental Setup
- **Model:** gemini-3.5-flash-lite
- **Prompt version:** v1
- **Evaluation dataset:** 50 manually labeled reviews
- **Classification:** Primary theme, secondary theme, sentiment, severity (0–5), and explanation
- **Storage:** SQLite (`results.db`)
- **Evaluation:** `evaluate.py`

### Results

| Metric | Original labels | Corrected labels |
|---|---:|---:|
| Exact theme agreement | 48% | 84% |
| Lenient theme agreement | 58% | 92% |
| Cohen's kappa | 0.43 | 0.81 |
| Exact severity agreement | 52% | 58% |
| Severity within ±1 | 90% | 90% |
| Mean absolute severity error | 0.60 | 0.54 |

### Label Corrections
The initial human annotations contained inconsistencies with the classification codebook.

18 of the 50 reviews were corrected, including:
- Merging `crash_performance` and `playback_bug` into `app_bug`.
- Reclassifying positive reviews without complaints as `praise_no_issue`.
- Distinguishing feature requests from general praise.
- Clarifying issues involving offline downloads and malfunctioning playback controls.

The original labels are preserved in `labeling_set.csv`, and the corrected labels are stored in `labeling_set_v2.csv`. All corrections are documented in `labeling_set_v2_changes.csv`.

**Methodological limitation:** The corrected labels were developed during the initial evaluation process, so the 84% agreement should be treated as a development-set result, not an unbiased estimate of generalization performance.

### Error Analysis
After label correction, 8 primary-theme mismatches remained.

Key sources of disagreement:
1. Reviews describing multiple issues without a clearly dominant complaint.
2. Confusion between playback bugs, offline downloads, and free-tier restrictions.
3. Feature requests appearing within otherwise positive reviews.
4. Ambiguous UI complaints.
5. Disappearing saved playlists versus disappearing downloaded content.

### Conclusion
Prompt v1 achieved 84% exact theme agreement and Cohen's kappa of 0.81 against the corrected labels. Severity predictions were within one point of human judgments for 90% of reviews.

The results provide a promising development baseline, but further validation is required.

### Planned Improvements for v2
- Improve primary-theme selection for multi-issue reviews.
- Clarify distinctions between overlapping categories.
- Better recognize actionable complaints or feature requests embedded within positive reviews.
- Preserve the same 50-review evaluation set for development comparison.
- Subsequently evaluate the selected configuration on a separate, independently labeled test set.

### Next Experiment
**Prompt v2 — Refined Category Definitions and Decision Rules**

## Experiment 2 — Refined Prompt (v2)

**Model:** gemini-3.5-flash-lite  
**Dataset:** Same 50 corrected human-labeled reviews  
**Changes:** Refined category definitions and primary-theme selection rules.

### Results

| Metric | V1 | V2 |
|---|---:|---:|
| Exact theme accuracy | 84% | 80% |
| Lenient theme accuracy | 92% | 92% |
| Cohen's kappa | 0.81 | 0.76 |
| Exact severity accuracy | 58% | 58% |
| Severity within ±1 | 90% | 92% |
| Mean severity error | 0.54 | 0.50 |

### Observations
- Primary-theme accuracy decreased by 4 percentage points.
- Severity predictions improved marginally.
- Six of the ten primary-theme mismatches included the human label as a secondary theme.
- Ambiguity remains in reviews containing multiple complaints.
- Some disagreements indicate inconsistencies or ambiguities in the human labeling codebook.

### Conclusion
Prompt v2 did not demonstrate an improvement in primary-theme classification over v1.

V1 is provisionally preferred, pending evaluation on an independent dataset.

**Next step:** Compare both prompts using a fresh human-labeled evaluation set that was not used during prompt development.

## Experiment 3 — Independent Validation

### Objective
Compare prompts v1 and v2 on 50 previously unseen, manually labeled Spotify reviews to assess generalization beyond the development dataset.

### Methodology
- 50 new reviews sampled without overlap with the development set.
- Human labels reviewed and finalized before model evaluation.
- Both prompts evaluated against identical reviews and reference labels.
- No prompt modifications during validation.

### Results

| Metric | V1 | V2 |
|---|---:|---:|
| Exact theme accuracy | 92% | 96% |
| Lenient theme accuracy | 96% | 98% |
| Cohen's kappa | 0.90 | 0.95 |
| Exact severity agreement | 68% | 72% |
| Severity within ±1 | 98% | 100% |
| Mean severity error | 0.34 | 0.28 |

### Findings
- Both prompts performed better on the validation set than on the development set.
- V2 outperformed v1 across all validation metrics.
- Both versions achieved 88% exact theme agreement when results from the 100 labeled reviews were combined.
- The observed differences are small given the sample size.

### Decision
Select **v2** as the provisional final configuration for full-dataset classification, based on its stronger validation performance and slightly better severity estimates.

### Limitations
The validation set has now been used for model selection and should not be treated as an untouched final test set. Results from 50 reviews provide limited precision and may not represent the full review population.

### Next Step
Classify the complete 500-review sample using prompt v2 and analyze recurring issues, severity distributions, and product improvement priorities.