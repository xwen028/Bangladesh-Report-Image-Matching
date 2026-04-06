# Bangladesh Report-Image Matching: Manual Annotation Ground Truth

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](https://claude.ai/chat/LICENSE) [![ENHANCE Project](https://img.shields.io/badge/project-ENHANCE-green.svg)](https://github.com/markwensmu/ENHANCE)

## Overview

This repository contains manually verified ground-truth annotations for matching PDF clinical report images to BMP video frames in laryngoscopy datasets from Bangladesh (NICRH and Labaid Hospital). This work is part of the ENHANCE project.

**Project Context:** After threshold-based automated matching failed (8.44% precision vs. 95% target), we pivoted to manual ground-truth construction using composite similarity scoring and human verification.

**Dataset Scope:** 204 candidate image pairs across 100 patients (80 Bangladesh NICRH, 20 Labaid), manually annotated with binary match labels, confidence ratings, and decision notes.

**Version:** Corrected version with protocol consistency enforcement.



## Repository Contents

### Primary Deliverable

**`candidate_pairs_REVISED.csv`** (204 rows)

- Master ground-truth dataset with all annotated candidate pairs
- **Columns:**
  - `Patient_ID`, `Dataset` (bangladesh/labaid)
  - `PDF_Image`, `BMP_Image` (source filenames)
  - `SSIM`, `pHash_Distance`, `ORB_Matches` (similarity metrics)
  - `Composite_Score` (weighted: 0.6×SSIM + 0.2×pHash + 0.2×ORB)
  - `match_label` (1.0 = exact same frame, 0.0 = different frames)
  - `confidence` (high/medium/low)
  - `notes` (annotation reasoning)
  - `review_date`, `reviewer`
- **Usage:** For supervised model training and evaluation
- **Quality:** 180 confirmed matches (88.2%), 24 no-matches (11.8%)

### Summary Documents

**`Manual_Verification_Summary.txt`**

- Match/no-match counts: 180 matches (88.2%), 24 no-matches (11.8%)
- Dataset breakdown: Bangladesh 86.2%, Labaid 95.6%
- Confidence distribution: 98.0% high confidence, 2.0% medium confidence
- Correction history note

**`Patients_No_Match.txt`**

- 3 patients without verified matches (1821, 1866, 1916)
- Interpretation notes on stringent matching criteria

**`Patient_Match_Summary.csv`**

- Per-patient statistics for all 100 patients
- Columns: `Patient_ID`, `Dataset`, `Total_Candidates`, `Match_Count`, `Has_Match`
- Patient coverage: 97/100 with at least one verified match (97.0%)

**`Handover_Note.txt`**

- Task documentation
- Methodology explanation (composite scoring, temporal filtering)
- Match criteria and confidence interpretation
- Usage notes for model training



### Methodology Documentation

**`annotation protocol.docx`**

- Detailed match criteria
- Confidence scoring scheme (high/medium/low definitions)
- Ambiguous case handling procedures
- Decision guidelines for edge cases

**`patient_candidate_stats.csv`**

- Candidate generation statistics per patient
- Before/after temporal filtering counts
- Confirms 100% patient coverage (100/100 patients)

**`temporal_filtering_stats.csv`**

- Temporal filtering impact: 875 → 204 pairs (-76.7%)
- Per-patient breakdown of filtering effect
- Window: ±5 frames (around 0.4 seconds at 25-30 fps)

### Visual Archive

**`manual_review_images/`** ([Access on OneDrive](https://smu-my.sharepoint.com/:f:/g/personal/markwen_smu_edu_sg/IgC26sE6h3KZS64l1m0vuS4iAXUFvVygF3UmlX2Vb1ZWOiw))

- Complete visual archive of all 204 reviewed candidate pairs
- **Structure:** 100 patient folders (`patient_XXXX/`), each containing 1-4 candidate subfolders (`candidate_YYYY/`)
- **Contents per candidate:**
  - `PDF_*.png` - Image extracted from clinical report PDF
  - `BMP_*.bmp` - Corresponding video frame from laryngoscopy
- **Purpose:** Side-by-side visual comparison for verification, audit, and inter-annotator reliability studies



## Key Results

### Overall Performance

- **Total candidates reviewed:** 204/204 (100%)
- **Confirmed matches:** 180 (88.2%)
- **No matches:** 24 (11.8%)
- **Patient coverage:** 97/100 with ≥1 match (97.0%)

### Dataset Breakdown

| Dataset          | Candidates | Matches | Match Rate |
| ---------------- | ---------- | ------- | ---------- |
| Bangladesh NICRH | 159        | 137     | 86.2%      |
| Labaid           | 45         | 43      | 95.6%      |

### Annotation Quality

- **High confidence:** 200 (98.0%)
- **Medium confidence:** 4 (2.0%)
- **Low confidence:** 0 (0.0%)

### Quality Metrics (Confirmed Matches Only)

- **Average Composite Score:** 0.943 ± 0.039
- **Average SSIM:** 0.981 ± 0.005
- **Score range:** 0.780 - 0.990



## Methodology Summary

### Candidate Generation

**Step 1: Quality Filtering**

- Computed composite similarity scores for all pairwise comparisons
- Formula: `Composite = 0.6×SSIM + 0.2×(1-pHash/256) + 0.2×(ORB/max_ORB)`
- Threshold: Composite score ≥ 0.3801 (75th percentile)
- Result: 10695 → 875 candidates

**Step 2: Temporal Filtering**

- Applied ±5 frame window to remove sequential near-duplicates
- Selected top-N candidates by composite score, skipping temporally close frames
- Result: 875 → 204 candidates (-76.7%)
- Ensures temporally diverse, non-redundant candidates

### Manual Verification Protocol

**Match Criteria (Strict):**

- EXACT same anatomical frame
- Same viewing angle
- Same visible structures (glottis, vocal folds, arytenoids)
- Same phase of respiration/phonation
- Same timestamp (no temporal difference)

**No Match Criteria:**

- Different anatomical views or structures
- Different viewing angles
- Sequential frames (even 0.1 seconds apart)
- Different respiratory/phonation phases
- Any uncertainty about timestamp alignment

**Conservative Approach:** When uncertain → NO MATCH

**Confidence Levels:**

- **High:** Decision immediately obvious, >95% expected inter-annotator agreement
- **Medium:** Minor uncertainty, around 80-90% expected agreement
- **Low:** Significant uncertainty, <80% expected agreement (default: NO MATCH)



## Usage for Model Training

This dataset is ready for:

### 1. Supervised Matching Model Training

```python
import pandas as pd
from sklearn.model_selection import train_test_split

# Load ground truth
df = pd.read_csv('candidate_pairs_REVISED.csv')

# Features: SSIM, pHash, ORB, Composite_Score
X = df[['SSIM', 'pHash_Distance', 'ORB_Matches', 'Composite_Score']]
y = df['match_label']  # 1.0 = match, 0.0 = no match

# Stratified split by patient (prevent leakage)
train_patients, test_patients = train_test_split(
    df['Patient_ID'].unique(), test_size=0.15, random_state=42
)

train_df = df[df['Patient_ID'].isin(train_patients)]
test_df = df[df['Patient_ID'].isin(test_patients)]
```

### 2. Baseline Performance Metrics

- **Positive examples:** 180 confirmed matches
- **Negative examples:** 24 no-matches
- **High confidence:** 98.0% (strong signal quality)
- **Recommended split:** 70% train, 15% validation, 15% test (stratify by patient)

### 3. Evaluation Metrics

```python
from sklearn.metrics import precision_score, recall_score, f1_score

# Evaluate model predictions
y_pred = model.predict(X_test)

precision = precision_score(y_test, y_pred)
recall = recall_score(y_test, y_pred)
f1 = f1_score(y_test, y_pred)
```



## Dataset Characteristics

### Filtering Impact

- **Original comparisons:** 10695 pairwise (all PDF × all BMP per patient)
- **After quality filter:** 875 pairs (composite score ≥ 75th percentile)
- **After temporal filter:** 204 pairs (±5 frame window)
- **Reduction:** -98.1% from exhaustive search

### Match Prevalence

- **88.2% match rate** reflects high-quality candidate selection
- Quality filtering and temporal filtering ensured manual review focused on likely matches
- Conservative annotation protocol (when uncertain → NO MATCH) maintained rigor

### Patient Coverage

- **100/100 patients** had candidates generated
- **97/100 patients** had ≥1 verified match
- **3/100 patients** without matches (1821, 1866, 1916 - all Bangladesh)



## File Structure

```
Bangladesh Manual Annotation v2/
│
├── candidate_pairs_REVISED.csv           # primary ground-truth dataset (204 pairs)
├── Manual_Verification_Summary.txt       # match counts and confidence breakdown
├── Patients_No_Match.txt                 # 3 patients without matches
├── Patient_Match_Summary.csv             # per-patient statistics (100 patients)
├── Handover_Note.txt                     # task documentation
│
│
├── annotation protocol.docx              # match criteria and examples
├── patient_candidate_stats.csv           # candidate generation stats
├── temporal_filtering_stats.csv          # filtering impact per patient
│
└── manual_review_images/                 # visual archive (OneDrive)
    └── [100 patient folders with side-by-side images]
```

