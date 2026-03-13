# Bangladesh Report Image Matching

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/)

## Overview

This repository documents a rigorous multi-phase validation approach for matching PDF report images to BMP reference images in laryngoscopy clinical datasets from Bangladesh. The project employs perceptual similarity metrics (SSIM, pHash, ORB) to identify matching frames between PDF clinical reports and BMP video captures.

**Key Achievement:** Sequential validation methodology that successfully identified threshold calibration failure before full deployment.

**Current Status:** Phase 2 completed with 8.44% precision (target: 95%). Threshold recalibration required before Phase 3 deployment.



## Repository Structure

### Working Notebooks
- `Bangladesh Image Annotation.ipynb`： Main working notebook for image matching development.
- `Bangladesh image sequential validation approach.ipynb`: Sequential validation implementation code.

### Data Descriptions

- `Bangladesh_NICRH_combined_description_with_images.csv`: Bangladesh NICRH dataset metadata.
- `Bangladesh_labaid_data_description_with_images.csv`: Labaid dataset metadata.

### First Validation Attempt (100 pairs)

- `manual_labels_clean.csv`: 100 manually labeled pairs with ground truth.
- `validation_similarity_with_confidence_bands.csv`: All 4161 pairs with confidence bands.
- `validation subset analysis threshold proposal.docx`: Initial threshold proposal and analysis.

### Second Validation Attempt (250 pairs)
- `expanded_validation_labeled.csv`: 250 manually labeled pairs (expanded validation set).
- `expanded_score_distributions.png`: Score distributions and separation patterns visualization.
- `threshold_optimization_results.csv`: Complete results from 80 threshold combinations.
- `Expanded Validation Analysis & Updated Threshold Proposal 1.docx`: Second validation analysis.

### Statistical Analysis

- `holdout_validation_results.json`: Train/test split performance metrics.
- `Expanded Validation Analysis & Updated Threshold Proposal 2.docx`: Statistical rigor analysis.

### Sequential Validation (Phase 1 Freeze + Phase 2 Deployment)
- `VALIDATION_README.md`: Complete validation protocol and documentation.
- `validation_v1_final.csv`: 250 pairs frozen validation dataset with versioning.
- `validation_v1_metadata.json`: Structured metadata with thresholds and performance.
- `phase2_predicted_matches_log.csv`: Match-level manual review data (237 matches).
- `phase2_review_log.csv`: Patient-level precision statistics (100 patients).
- `phase2_results_summary.json`: Structured metrics and decision outcome.
- `phase2_results_visualization.png`: Score distribution plots showing threshold overlap.
- `Phase 2 Deployment Results.docx`: Technical report with root cause analysis.



## Methodology Evolution

### Phase 1: First Validation Attempt (100 pairs)

**Objective:** Establish initial similarity thresholds for PDF-BMP image matching.

**Approach:**
- **Dataset:** 30 patients (20 Bangladesh NICRH, 10 Labaid) via stratified random sampling.
- **Image Extraction:** PyMuPDF lossless extraction (199 PDF images, 592 BMP images).
- **Standardization:** 512×512 grayscale, CLAHE normalization (clipLimit=2.0, tileGridSize=8×8), 2% border removal, LANCZOS4 interpolation.
- **Similarity Metrics:** 4161 pairwise comparisons using:
  - SSIM (Structural Similarity Index): 0-1 scale, higher = more similar
  - pHash (Perceptual Hash): 0-256 scale, lower = more similar
  - ORB (Oriented FAST and Rotated BRIEF): 0+ scale, higher = more similar
- **Manual Labeling:** 100 sampled pairs (30 high-confidence, 50 medium-confidence, 20 low-confidence).

**Results:**
- **Thresholds:** SSIM ≥ 0.98, pHash ≤ 15, ORB ≥ 250
- **Performance:** Precision = 86.7%, Recall = 100%, F1 = 0.929
- **Limitation:** Precision below 95% target
- **Confidence Bands Defined:**
  - High Confidence Match: SSIM≥0.99 AND pHash≤5 AND ORB≥300
  - Medium Confidence: Near threshold zone or conflicting metrics
  - No Match: Cases not meeting high or medium criteria

**Files:**

- `manual_labels_clean.csv`: 100 manually labeled pairs.
- `validation_similarity_with_confidence_bands.csv`: All 4161 pairs classified.
- `validation subset analysis threshold proposal.docx`: Analysis report.



### Phase 2: Second Validation Attempt (250 pairs)

**Objective:** Achieve ≥95% precision through expanded validation and threshold recalibration.

**Changes from Phase 1:**
1. **Sample Size:** Expanded from 100 to 250 manually labeled pairs (target: 250-300).
2. **Sampling Strategy:** Stratified across full similarity distribution (not confidence bands) to avoid selection bias.
3. **Priority Shift:** Prioritize precision over recall.
4. **Threshold Grid Search:** Evaluated 80 threshold combinations to identify optimal configuration.

**Results:**
- **Updated Thresholds:** SSIM ≥ 0.992, pHash ≤ 3, ORB ≥ 450
- **Performance:** Precision = 100% (95% CI: [64.6%, 100.0%]), Recall = 58.3% (95% CI: [32.0%, 80.7%]), F1 = 0.737
- **Confusion Matrix:** True Positives = 7, False Positives = 0, True Negatives = 238, False Negatives = 5
- **Achievement:** Zero false positives in 250-sample validation set

**Files:**

- `expanded_validation_labeled.csv`: All 250 manually labeled pairs.
- `expanded_score_distributions.png`: Visualization of score distributions.
- `threshold_optimization_results.csv`: Complete threshold grid search results.
- `Expanded Validation Analysis & Updated Threshold Proposal 1.docx`: Analysis report.



### Phase 3: Statistical Rigor Analysis

**Objective:** Address four critical statistical concerns raised during review.

**Analyses Performed:**

**1. Prevalence Justification**
- **Observed:** 4.8% prevalence (12 positives / 250 pairs; 95% CI: [2.8%, 8.2%])
- **Estimated Full Pool:** 3.1% prevalence (130 matches / 4,161 comparisons)
- **Justification:** Exhaustive pairwise comparison inherently creates imbalanced dataset
  - Example: Patient with 6 PDF images × 40 BMP images = 240 comparisons
  - Only 6 true matches → 2.5% prevalence

**2. Rule of Three Upper Bound**

- **Calculation:** 3/238 negatives = 1.3% upper bound on false positive rate (95% CI)
- **Interpretation:** With 95% confidence, true FP rate ≤ 1.3%

**3. Hold-out Validation**
- **Split:** 80/20 stratified split
  - Training: 199 pairs with 9 positives
  - Test: 51 pairs with 3 positives
- **Method:** Tuned 80 threshold combinations exclusively on training set
- **Results:**
  - Training: Precision = 100%, Recall = 55.6%
  - Test (Unbiased): Precision = 100%, Recall = 66.7%
- **Finding:** No evidence of overfitting (test recall > training recall)

**4. Statistical Stability Assessment**
- **Test Set CI:** 95% CI for precision = [34.2%, 100.0%] (based on 2 TPs)
- **Limitation:** Lower bound falls well below 95% requirement
- **Requirement:** 30-50 test TPs needed for CI lower bound ≥95%
- **Implication:** Would require labeling 3,000-5,000 additional pairs (impractical)

**Conclusion:**  
While point estimates show strong performance, the confidence interval remains wide due to inherently low prevalence of positive cases. Achieving definitive statistical proof of ≥95% precision would require impractical labeling effort.

**Files:**

- `holdout_validation_results.json`: Train/test split performance metrics.
- `Expanded Validation Analysis & Updated Threshold Proposal 2.docx`: Statistical analysis report.



### Phase 4: Sequential Validation Deployment

**Objective:** Real-world validation on 100 patients with manual review of all predicted matches.

#### Step 1: Phase 1 Annotation Freeze

**Deliverables:**
- `validation_v1_final.csv`: 250 pairs with versioning metadata (freeze_date, labeler, version)
- `validation_v1_metadata.json`: Structured metadata including:
  - Validated thresholds (SSIM≥0.992, pHash≤3, ORB≥450)
  - Performance metrics (precision, recall, F1)
  - Patient lists (30 validation patients excluded from Phase 2)
  - Timestamp and versioning information
- `VALIDATION_README.md` - Complete documentation:
  - Validation protocol and labeling criteria
  - Known limitations and ambiguous cases
  - Usage guidelines for future work

**Data Exclusion:** 30 validation patients (20 Bangladesh, 10 Labaid) excluded from Phase 2 to prevent data leakage.

#### Step 2: Phase 2 Deployment (100 Patients)

**Scope:**
- **Patients:** 100 (80 Bangladesh NICRH, 20 Labaid)
- **Total Comparisons:** 10695 pairwise PDF-BMP comparisons
- **Predicted Matches:** 237 pairs passed thresholds
- **Manual Review:** 237/237 completed (100% coverage)

**Processing Pipeline:**
1. **PDF Extraction:** PyMuPDF lossless extraction
2. **Image Standardization:** 512×512 grayscale, CLAHE (clipLimit=2.0), 2% border removal, LANCZOS4
3. **Similarity Computation:** SSIM, pHash, ORB for all pairs
4. **Threshold Application:** SSIM≥0.992 AND pHash≤3 AND ORB≥450
5. **Manual Review:** Side-by-side comparison with confidence ratings (high/medium/low)

#### Step 3: Phase 2 Results - **Threshold Validation Failure**

**Critical Finding:**
- **Observed Precision:** 8.44% (95% CI: [5.53%, 12.67%])
- **Target Precision:** 95%
- **Gap:** -86.56 percentage points
- **Confirmed Matches:** 20 out of 237 predicted matches
- **False Positives:** 217 (91.56%)
- **Decision:** RECALIBRATE thresholds before Phase 3

**Patient-Level Analysis:**
- **Patients with Confirmed Matches:** 6/80 (7.5%)
- **Patients with Only False Positives:** 74/80 (92.5%)
- **Average Predicted Matches per Patient:** 3.0
- **Average Confirmed Matches per Patient:** 0.25
- **Average False Positives per Patient:** 2.7

**High-Performing Patients (≥50% precision):**
- Patient 241 (Labaid): 6/6 confirmed (100%)
- Patient 224 (Labaid): 5/6 confirmed (83.3%)
- Patient 237 (Labaid): 3/5 confirmed (60.0%)
- Patient 231 (Labaid): 3/6 confirmed (50.0%)

**Dataset Disparity:**
- **Bangladesh NICRH:** 2.14% precision (3/140 matches)
- **Labaid:** 17.53% precision (17/97 matches)
- **Ratio:** Labaid 8.2× higher than Bangladesh
- **Hypothesis:** Different PDF image extraction characteristics, compression artifacts, or metadata handling.

**Similarity Score Overlap Analysis:**

| Metric | Confirmed Matches | False Positives | Difference |
|--------|------------------|-----------------|------------|
| SSIM | 0.9961 ± 0.0014 | 0.9949 ± 0.0018 | 0.0012 |
| pHash | 0.30 ± 0.73 | 0.84 ± 0.99 | 0.54 |
| ORB | 468.5 ± 7.7 | 466.9 ± 8.4 | 1.6 |

**Conclusion:** Extensive overlap between confirmed matches and false positives across all three metrics, indicating insufficient discriminatory power at current threshold levels.

**Confidence Assessment:**
- High Confidence: 233/237 (98.3%)
- Medium Confidence: 4/237 (1.7%)
- Low Confidence: 0/237 (0%)

Reviewer was highly confident in 98% of decisions, indicating clear visual differences despite minimal similarity score separation.

**Files:**

- `phase2_predicted_matches_log.csv`: Match-level manual review data (237 rows)
  - Contains: Patient_ID, similarity scores, manual review decision (1=confirmed, 0=false positive), confidence level, notes, review date
- `phase2_review_log.csv`: Patient-level precision statistics (100 patients)
  - Contains: Patient_ID, total comparisons, predicted matches, confirmed matches, false positives, precision, review status
- `phase2_results_summary.json`: Structured metrics and decision outcome
- `phase2_results_visualization.png`: 6-panel visualization showing score distributions
- `Phase 2 Deployment Results.docx`: Comprehensive technical report with root cause analysis



## Next Steps: Threshold Recalibration

### Stricter Thresholds

**Approach:**

- Analyze the 20 confirmed matches from Phase 2 to identify tighter threshold ranges
- Candidate Thresholds based on confirmed match distributions:
  - SSIM ≥ 0.997 (vs. current 0.992)
  - pHash = 0 (vs. current ≤3)
  - ORB ≥ 475 (vs. current 450)
- Re-run Phase 2 processing with new thresholds on same 100 patients
- Target: Achieve ≥95% precision before Phase 3 deployment

**Rationale:**  
Confirmed matches cluster at SSIM≥0.997 and pHash=0. Stricter thresholds may eliminate most false positives while retaining true matches.

**Expected Outcome:**
- Reduced recall (fewer predicted matches)
- Increased precision (higher proportion confirmed)
- Acceptable trade-off for production deployment



## Technical Specifications

### Image Preprocessing Pipeline
```python
# 1. PDF Extraction (PyMuPDF - lossless)
import fitz
doc = fitz.open(pdf_path)
base_image = doc.extract_image(xref)
image_bytes = base_image["image"]

# 2. image Standardization
from PIL import Image
import cv2
import numpy as np

# load and convert to grayscale
img = Image.open(io.BytesIO(image_bytes)).convert('L')

# remove 2% border (eliminate PDF embedding artifacts)
h, w = img.shape
crop_h, crop_w = int(h * 0.02), int(w * 0.02)
img = img[crop_h:-crop_h, crop_w:-crop_w]

# resize to 512×512 (LANCZOS4 interpolation)
img = cv2.resize(img, (512, 512), interpolation=cv2.INTER_LANCZOS4)

# apply CLAHE (Contrast Limited Adaptive Histogram Equalization)
clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8, 8))
img = clahe.apply(img)
```

### Similarity Metrics

**SSIM (Structural Similarity Index)**
```python
from skimage.metrics import structural_similarity as ssim
ssim_score = ssim(img1, img2)
# Range: [0, 1], higher = more similar
# Captures: Luminance, contrast, structure.
```

**pHash (Perceptual Hash)**
```python
import imagehash
from PIL import Image
hash1 = imagehash.phash(Image.fromarray(img1), hash_size=16)
hash2 = imagehash.phash(Image.fromarray(img2), hash_size=16)
phash_distance = hash1 - hash2  # Hamming distance
# Range: [0, 256], lower = more similar
# Robust to: Minor variations, brightness, contrast
```

**ORB (Oriented FAST and Rotated BRIEF)**
```python
import cv2
orb = cv2.ORB_create(nfeatures=500)
kp1, des1 = orb.detectAndCompute(img1, None)
kp2, des2 = orb.detectAndCompute(img2, None)
bf = cv2.BFMatcher(cv2.NORM_HAMMING, crossCheck=True)
matches = bf.match(des1, des2)
good_matches = [m for m in matches if m.distance < 50]
orb_score = len(good_matches)
# Range: [0, ∞], higher = more similar
# Captures: Keypoint-based structural matching
```

### Threshold Application

**Conjunction (AND) Logic:**
```python
def is_match(ssim, phash, orb, thresholds):
    return (ssim >= thresholds['ssim'] and 
            phash <= thresholds['phash'] and 
            orb >= thresholds['orb'])
```

All three conditions must be satisfied simultaneously.

**Current Thresholds (Phase 2):**

- SSIM ≥ 0.992
- pHash ≤ 3
- ORB ≥ 450



## Manual Review Criteria

**Confirmed Match (1):**
- Exact same anatomical frame.
- Same viewing angle and visible structures.
- Same anatomical landmarks (glottis, vocal folds, arytenoids).
- Minor brightness/contrast differences acceptable (due to CLAHE normalization).

**False Positive (0):**
- Different anatomical views or structures.
- Sequential frames (similar but not identical).
- Different viewing angles.
- Temporal neighbors (frames captured seconds apart).
- Different phases of respiration or phonation.

**Confidence Levels:**
- **High:** Clear visual distinction, no ambiguity, decision immediately obvious.
- **Medium:** Minor ambiguity (e.g., very similar frames), but decision defensible with careful inspection.

**Ambiguous Cases Handling:**
- When uncertain, err on the side of false positive (conservative approach).
- Document reasoning in notes field.
- Flag for secondary review if confidence is low.



## Key Findings Summary

| Metric | Phase 1 (250 pairs) | Phase 2 (237 matches) | Change |
|--------|--------------------|-----------------------|--------|
| Sample Size | 250 pairs | 237 predicted matches | -5.2% |
| Precision | 100% (CI: 64.6-100%) | 8.44% (CI: 5.53-12.67%) | -91.56 percentage points |
| False Positives | 0 | 217 | +217 |
| Confirmed Matches | 7 | 20 | +13 |
| Threshold Strategy | SSIM≥0.992 | Same thresholds |  |
| Decision | Proceed to Phase 2 | RECALIBRATE |  |



## Dataset Information

**Bangladesh NICRH:**
- **Size:** 505 patients
- **Report Type:** Narrative clinical reports
- **Phase 2 Precision:** 2.14% (3/140 matches)
- **Characteristics:** May have different image extraction characteristics

**Labaid:**

- **Size:** 311 patients
- **Report Type:** Structured procedure reports
- **Phase 2 Precision:** 17.53% (17/97 matches)
- **Characteristics:** Higher precision, possibly better PDF image quality

**Total Dataset:** 816 patients (807 after excluding 9 duplicates)



## Statistical Methods

### Wilson Score Confidence Interval

Used for binomial proportions with small samples:
```python
from statsmodels.stats.proportion import proportion_confint

# Example: 20 successes in 237 trials.
lower, upper = proportion_confint(20, 237, alpha=0.05, method='wilson')
# Returns: (0.0553, 0.1267) or 5.53% to 12.67%
```

**Advantages:**
- More conservative than normal approximation.
- Valid even with 0% or 100% success rates.
- Provides asymmetric intervals when needed.

### Rule of Three

Upper bound estimation when 0 events observed:
```python
# Formula: 3/n (where n = number of trials)
# Example: 0 false positives in 238 negatives
upper_bound = 3 / 238  # = 0.013 or 1.3%
```

**Interpretation:** With 95% confidence, true false positive rate ≤ 1.3%.

### Stratified Sampling

Ensures representative coverage across similarity distributions:
```python
import pandas as pd
from sklearn.model_selection import train_test_split

# Stratify by similarity quantiles
df['ssim_bin'] = pd.qcut(df['ssim'], q=5, labels=False)
train, test = train_test_split(
    df, test_size=0.2, stratify=df['ssim_bin'], random_state=42
)
```

**Prevents:** Selection bias from confidence-band-based sampling.



## Reproducibility

All analysis code is available in:
- **Main Development:** `Bangladesh Image Annotation.ipynb`
- **Sequential Validation:** `Bangladesh image sequential validation approach.ipynb`

### Dependencies
```
python>=3.8
pandas>=1.3.0
numpy>=1.21.0
opencv-python>=4.5.0
scikit-image>=0.18.0
imagehash>=4.2.1
PyMuPDF>=1.18.0
scipy>=1.7.0
matplotlib>=3.4.0
seaborn>=0.11.0
ipywidgets>=7.6.0
statsmodels>=0.13.0
```

### Installation
```bash
pip install -r requirements.txt
```

### Usage
```python
# 1. load and preprocess images
from preprocessing import extract_pdf_images, standardize_images

pdf_images = extract_pdf_images('patient_123.pdf')
bmp_images = load_bmp_images('patient_123/')
all_images = standardize_images(pdf_images + bmp_images)

# 2. compute similarity scores
from similarity import compute_ssim, compute_phash, compute_orb

for pdf_img in pdf_images:
    for bmp_img in bmp_images:
        ssim = compute_ssim(pdf_img, bmp_img)
        phash = compute_phash(pdf_img, bmp_img)
        orb = compute_orb(pdf_img, bmp_img)

# 3. apply thresholds
is_match = (ssim >= 0.992 and phash <= 3 and orb >= 450)
```



## Citation

If you use this methodology in your research, please cite:
```bibtex
@misc{bangladesh_image_matching_2026,
  title = {Bangladesh Report Image Matching: Sequential Validation Approach},
  year = {2026},
  publisher = {GitHub},
  journal = {GitHub Repository},
  howpublished = {\url{https://github.com/markwensmu/Bangladesh-Report-Image-Matching}}
}
```



## License

### Code

The code in this repository is licensed under the MIT License.

### Data Availability

The datasets used in this research are from Bangladesh NICRH and Labaid Specialized Hospital. Due to patient privacy and institutional agreements, the raw data is not included in this repository. 

**Data Access:** Processed data files (similarity scores, manual annotations, metadata) are available upon reasonable request for academic research purposes.

---

## Appendix: File Descriptions

### Core Validation Files

| File | Description | Rows | Key Columns |
|------|-------------|------|-------------|
| `validation_v1_final.csv` | Frozen 250-pair validation set | 250 | Ground_Truth_Match, ssim_score, phash_distance, orb_matches |
| `validation_v1_metadata.json` | Validation metadata | — | thresholds, performance_metrics, patient_lists |
| `VALIDATION_README.md` | Validation protocol documentation | — | Labeling criteria, limitations, usage |

### Phase 2 Results Files

| File | Description | Rows | Key Columns |
|------|-------------|------|-------------|
| `phase2_predicted_matches_log.csv` | Match-level review data | 237 | Manual_Review_Result, Confidence, Notes |
| `phase2_review_log.csv` | Patient-level statistics | 100 | Predicted_Matches, Confirmed_Matches, Precision |
| `phase2_results_summary.json` | Structured metrics | — | precision, dataset_breakdown, score_analysis |
| `phase2_results_visualization.png` | Score distributions | — | SSIM/pHash/ORB histograms |

### Historical Files

| File | Description | Phase |
|------|-------------|-------|
| `manual_labels_clean.csv` | Initial 100 labeled pairs | Phase 1 |
| `expanded_validation_labeled.csv` | Expanded 250 labeled pairs | Phase 2 |
| `holdout_validation_results.json` | Train/test split metrics | Phase 3 |
| `threshold_optimization_results.csv` | Grid search results | Phase 2 |

---

**Last Updated:** 2026-03-13  
**Repository Status:** In Development  
**Next Milestone:** Threshold Recalibration
