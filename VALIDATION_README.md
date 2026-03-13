# Bangladesh Image Matching Validation Dataset v1.0

## Overview

This frozen validation dataset contains 250 manually labeled PDF-BMP image pairs used to calibrate and validate thresholds for automated image matching in the Bangladesh laryngoscopy dataset.

**Version:** 1.0  
**Validation Patients:** 30 (20 Bangladesh NICRH, 10 Labaid)

## Dataset Structure

### File: `validation_v1_final.csv`

**Columns:**
- `version`: Dataset version (1.0)
- `freeze_date`: Date of annotation freeze
- `labeler`: Person who labeled the data
- `Patient_ID`: Unique patient identifier
- `Dataset`: Source dataset (bangladesh/labaid)
- `PDF_Image`: Filename of standardized PDF-extracted image
- `BMP_Image`: Filename of standardized BMP reference image
- `ssim_score`: Structural Similarity Index (0-1, higher = more similar)
- `phash_distance`: Perceptual hash distance (0-256, lower = more similar)
- `orb_matches`: ORB keypoint matches (0+, higher = more similar)
- `Ground_Truth_Match`: Manual label (1 = same image, 0 = different images)
- `Labeler_Confidence`: Labeler's confidence (high/medium/low)
- `Notes`: Observations about ambiguous cases
- `PDF_Path`: Full path to PDF-extracted image
- `BMP_Path`: Full path to BMP reference image

**Statistics:**
- Total pairs: 250
- Positive cases (matches): 12 (4.8%)
- Negative cases (non-matches): 238 (95.2%)

## Labeling Methodology

### Sampling Strategy

Stratified sampling across the full similarity score distribution to avoid selection bias:
- Not limited to confidence bands
- Ensured coverage of high, medium, and low similarity regions
- Maintained representative prevalence (~5% positives)

### Labeling Criteria

**Match (1):** The PDF image and BMP image show the **exact same frame** from the laryngoscopy video.

**Criteria for matching:**
- Identical anatomical landmarks
- Same scope position and orientation
- Same lighting conditions
- Same timestamp (if visible)

**Non-match (0):** The images are different frames, even if they show:
- The same patient
- The same anatomical region
- Similar views taken seconds apart

### Ambiguity Handling

**Borderline Cases:**
Some pairs showed the same anatomical view but with differences in:
- Timestamp (frames captured seconds apart)
- Lighting conditions (slight variations)
- Scope positioning (minor movements)

**Decision Rule:**
If images were captured at different timestamps or showed any perceptible difference in structure, they were labeled as non-matches (0), even if from the same procedure.

**Confidence Levels:**

- **High:** Clear match or clear non-match, no ambiguity
- **Medium:** Same anatomical view but different timestamp/lighting, required careful judgment
- **Low:** Significant uncertainty (rare, only ~0-2 cases)

### Documented Ambiguous Cases

**Patient 2303 (High-scoring non-match):**
- SSIM=0.991, pHash=2, ORB=442
- Same anatomical view, different frames taken 25 seconds apart (12:34:43 PM vs 12:35:08 PM)
- Labeled as non-match due to lighting difference
- Note: "Same anatomical view but light in the middle"

**Patients 529, 2703, 2668, 2207 (Low-scoring matches):**
- These were labeled as matches despite low similarity scores
- Represent genuinely difficult cases with temporal/lighting variations
- SSIM range: 0.465-0.604
- Notes document specific differences observed

## Validated Thresholds

Based on this validation dataset, the following conservative thresholds were established:
```
SSIM ≥ 0.992
pHash Distance ≤ 3
ORB Matches ≥ 450
```

A match is predicted when all three conditions are met simultaneously.

## Performance Metrics

**250-pair validation (all samples):**
- Precision: 100.0% (95% CI: [64.6%, 100.0%])
- Recall: 58.3% (95% CI: [32.0%, 80.7%])
- F1 Score: 0.737
- True Positives: 7
- False Positives: 0
- True Negatives: 238
- False Negatives: 5

**Hold-out validation (80/20 split):**
- Training: 199 pairs (9 positives)
- Test: 51 pairs (3 positives)
- Test Precision: 100.0%
- Test Recall: 66.7%
- No overfitting detected

**Rule of Three:**
- FP rate upper bound: 1.3% (95% CI)

## Known Limitations

1. **Statistical Power:** Only 12 positive cases limits confidence interval precision. Lower bound of precision CI (64.6%) is below 95% target, indicating need for larger validation in Phase 2.

2. **Low Prevalence:** 4.8% prevalence is inherent to exhaustive pairwise matching (6 matches out of 240 comparisons per patient).

3. **Missed Matches:** 5 cases labeled as matches fall below conservative thresholds. These represent genuinely ambiguous cases requiring clinical review.

## Usage

This frozen dataset should be used for:
- Reporting validation metrics
- Threshold calibration reference
- Comparison with Phase 2 deployment results

This dataset should not be modified or relabeled. Any corrections should be documented in a separate changelog and result in a new version (v1.1, v2.0, etc.).

## Phase 2 Deployment Plan

The validated thresholds will be applied to the first 100 patients with manual review of all predicted matches. Results will be logged in a structured format to compute observed precision and determine whether to proceed to full-scale deployment or recalibrate thresholds.

