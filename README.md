# Bangladesh Report-Image Matching

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![ENHANCE Project](https://img.shields.io/badge/project-ENHANCE-green.svg)](https://github.com/markwensmu/ENHANCE)

## Overview

This repository contains manually verified ground-truth annotations for matching PDF clinical report images to BMP video frames in laryngoscopy datasets from Bangladesh (NICRH and Labaid Hospital), as well as the full automated processing deliverables for the complete 807-patient dataset. This work is part of the ENHANCE project.

**Project Context:** After threshold-based automated matching failed (8.44% precision vs. 95% target), we pivoted to manual ground-truth construction using composite similarity scoring and human verification. Following completion of the 100-patient manual annotation, the same processing pipeline was scaled to the full 807-patient dataset using automated classification and similarity scoring.

---

## Repository Structure

```
Bangladesh Manual Annotation v2/          # Manual annotation (100 patients)
│
├── candidate_pairs_REVISED.csv           # Primary ground-truth dataset (204 pairs)
├── Manual_Verification_Summary.txt       # Match counts and confidence breakdown
├── Patients_No_Match.txt                 # 3 patients without matches
├── Patient_Match_Summary.csv             # Per-patient statistics (100 patients)
├── Handover_Note.txt                     # Task documentation
├── annotation protocol.docx             # Match criteria and examples
├── patient_candidate_stats.csv           # Candidate generation stats
├── temporal_filtering_stats.csv          # Filtering impact per patient
└── manual_review_images/                 # Visual archive (OneDrive)

Bangladesh deliverables_v3/               # Full automated processing (807 patients)
│
├── Case_Level_Mapping_v2.csv             # Primary case-level mapping (807 cases)
├── Complete_Clinical_Metadata_v3.csv     # Standardised clinical attributes (807 patients)
├── Complete_PDF_Image_Inventory.csv      # Image-level classification (5,358 images)
└── Processing_Log.csv                    # Per-patient processing status (807 patients)
```

---

## Bangladesh deliverables_v3 — Full Dataset (807 Patients)

### Overview

This folder contains the complete automated processing outputs for the full Bangladesh laryngoscopy dataset (496 NICRH + 311 Labaid patients), produced by scaling the same PDF extraction and similarity scoring pipeline used in the 100-patient manual annotation phase.

**Processing Summary:**

| Metric | Value |
|---|---|
| Total patients processed | 807 |
| Fully complete (`complete`) | 801 |
| Complete with PDF ID mismatch (`complete_pdf_id_mismatch`) | 4 |
| Incomplete — data gaps | 2 |
| Total PDF images extracted | 5,358 |
| — Anatomical snapshots | 3,429 |
| — Non-anatomical (headers/logos/borders) | 1,929 |
| Processing errors | 0 |

### Files

#### `Case_Level_Mapping_v2.csv` (807 rows)

Primary case-level mapping document. For each patient it records:

- `patient_id`, `dataset`, `dataset_source` — patient and institution identifiers
- `pdf_filename` — source PDF report filename
- `pdf_identity_number` — identity number printed inside the PDF (recorded separately where it differs from `patient_id` due to a typographical error at source)
- `total_pdf_images`, `total_snapshot_images`, `total_non_anatomical` — image counts
- `non_anatomical_types` — content types of non-anatomical images (e.g. `report_header; hospital_logo`)
- `snapshot_image_ids` — IDs of images classified as anatomical snapshots
- `automated_best_match_frames` — BMP frames selected by composite similarity scoring
- `avg_best_composite_score` — mean composite score across snapshot images
- `clinician_designated_frames` — frames recorded in the `report_images` field of the source metadata (extracted from PDF reports by a prior PyMuPDF pipeline)
- `total_clinician_frames` — count of clinician-designated frames
- `frames_in_both` — overlap count between automated and clinician-designated frames
- `mapping_status` — one of: `complete`, `complete_pdf_id_mismatch`, `no_bmp_pdf_correspondence`, `pdf_incomplete_no_images`
- `data_notes` — explanation of ID discrepancy or data gap where applicable

#### `Complete_Clinical_Metadata_v3.csv` (807 rows)

Standardised clinical attributes extracted from both source metadata CSVs. All fields were originally parsed from PDF reports by a prior automated PyMuPDF extraction pipeline; no manual annotation was applied.

- `patient_name`, `visit_date`, `age`, `sex`
- `instrument`, `procedure`, `indication`, `medication`
- `report_images` — BMP frame list corresponding to the PDF report snapshots
- `pdf_identity_number` — identity number printed inside the PDF (recorded separately where it differs from `patient_id`)
- `total_clinician_frames`, `total_pdf_images_extracted`, `total_anatomical_snapshots`, `total_non_anatomical`
- `data_notes` — populated where an ID discrepancy or data gap exists

**Formatting standardisation applied by current pipeline:**
- NICRH's combined `Age/Sex` field split into separate `age` and `sex` columns
- Age column cleaned to numeric only: suffixes such as `65yer`, `45YEARS`, `80YER` stripped; `00` (unknown) and implausible values set to null

#### `Complete_PDF_Image_Inventory.csv` (5,358 rows)

Image-level detail for every image extracted from every PDF report. Fully automated.

- `patient_id`, `dataset`, `dataset_source`, `pdf_filename`, `pdf_img_id`
- `is_report_snapshot` — boolean; True if classified as an anatomical laryngoscopy frame
- `content_type` — one of: `laryngoscopy_snapshot`, `possible_snapshot`, `report_header`, `hospital_logo`, `report_border`, `report_banner`, `report_page`, `report_background`, `decorative_element`
- `image_width`, `image_height`
- `best_matching_bmp` — BMP frame with highest composite similarity score
- `best_composite_score`, `best_ssim`, `best_phash_distance`, `best_orb_matches`

**Classification heuristics:**
- Anatomical snapshot: width ≥ 400px, height ≥ 300px, aspect ratio 1.2–1.9, pixel variance > 1,000
- Non-anatomical: classified by dimension, aspect ratio, and variance thresholds

**Similarity scoring:**
- Composite = 0.6 × SSIM + 0.2 × (1 − pHash/256) + 0.2 × (ORB/max_ORB)
- Up to 50 BMP frames sampled per patient; all images preprocessed with border crop, 512×512 resize, and CLAHE contrast enhancement

#### `Processing_Log.csv` (807 rows)

Per-patient processing record.

- `patient_id`, `status` (`SUCCESS`, `PARTIAL`, `SKIPPED`, `ERROR`)
- `source_directory`, `pdf_images`, `bmp_frames`, `processing_time`

### Cases With Notes (6 patients)

| Patient ID | Issue | Status |
|---|---|---|
| 310 | PDF identity number is 311 (typographical error at source). Directory ID used as `patient_id`; both IDs recorded. Report images extracted and populated. | `complete_pdf_id_mismatch` |
| 1821 | PDF identity number is 2821 (typographical error at source). Directory ID used as `patient_id`; both IDs recorded. Report images extracted and populated. | `complete_pdf_id_mismatch` |
| 1866 | PDF identity number is 2866 (typographical error at source). Directory ID used as `patient_id`; both IDs recorded. Report images extracted and populated. | `complete_pdf_id_mismatch` |
| 1916 | PDF identity number is 2916 (typographical error at source). Directory ID used as `patient_id`; both IDs recorded. Report images extracted and populated. | `complete_pdf_id_mismatch` |
| 475 | BMP frames exist but are not embedded inside the PDF report; no frame correspondence possible. | `no_bmp_pdf_correspondence` |
| 516 | PDF report contains no embedded images; no frame mapping possible. | `pdf_incomplete_no_images` |

---

## Bangladesh Manual Annotation v2 — Ground Truth (100 Patients)

### Dataset Scope

204 candidate image pairs across 100 patients (80 Bangladesh NICRH, 20 Labaid), manually annotated with binary match labels, confidence ratings, and decision notes.

**Version:** Corrected version with protocol consistency enforcement.

### Files

#### `candidate_pairs_REVISED.csv` (204 rows)

Master ground-truth dataset with all annotated candidate pairs.

- `Patient_ID`, `Dataset` (bangladesh/labaid)
- `PDF_Image`, `BMP_Image` (source filenames)
- `SSIM`, `pHash_Distance`, `ORB_Matches` (similarity metrics)
- `Composite_Score` (weighted: 0.6×SSIM + 0.2×pHash + 0.2×ORB)
- `match_label` (1.0 = exact same frame, 0.0 = different frames)
- `confidence` (high/medium/low)
- `notes` (annotation reasoning)
- `review_date`, `reviewer`

**Usage:** For supervised model training and evaluation.  
**Quality:** 180 confirmed matches (88.2%), 24 no-matches (11.8%)

#### `Manual_Verification_Summary.txt`

- Match/no-match counts: 180 matches (88.2%), 24 no-matches (11.8%)
- Dataset breakdown: Bangladesh 86.2%, Labaid 95.6%
- Confidence distribution: 98.0% high confidence, 2.0% medium confidence

#### `Patients_No_Match.txt`

3 patients without verified matches (1821, 1866, 1916) with interpretation notes.

#### `Patient_Match_Summary.csv`

Per-patient statistics for all 100 patients: `Patient_ID`, `Dataset`, `Total_Candidates`, `Match_Count`, `Has_Match`. Patient coverage: 97/100 with at least one verified match.

#### `Handover_Note.txt`

Task documentation, methodology explanation, match criteria, confidence interpretation, and usage notes.

#### `annotation protocol.docx`

Detailed match criteria, confidence scoring scheme, ambiguous case handling, and decision guidelines.

#### `patient_candidate_stats.csv`

Candidate generation statistics per patient, before/after temporal filtering counts.

#### `temporal_filtering_stats.csv`

Temporal filtering impact: 875 → 204 pairs (−76.7%), per-patient breakdown.

#### `manual_review_images/` ([Access on OneDrive](https://smu-my.sharepoint.com/:f:/g/personal/markwen_smu_edu_sg/IgC26sE6h3KZS64l1m0vuS4iAXUFvVygF3UmlX2Vb1ZWOiw))

Complete visual archive of all 204 reviewed candidate pairs. Structure: 100 patient folders (`patient_XXXX/`), each containing 1–4 candidate subfolders (`candidate_YYYY/`) with `PDF_*.png` and `BMP_*.bmp` side-by-side for verification and audit.

### Key Results

**Overall Performance**

- Total candidates reviewed: 204/204 (100%)
- Confirmed matches: 180 (88.2%)
- No matches: 24 (11.8%)
- Patient coverage: 97/100 with ≥1 match (97.0%)

**Dataset Breakdown**

| Dataset | Candidates | Matches | Match Rate |
|---|---|---|---|
| Bangladesh NICRH | 159 | 137 | 86.2% |
| Labaid | 45 | 43 | 95.6% |

**Annotation Quality**

| Confidence | Count | Percentage |
|---|---|---|
| High | 200 | 98.0% |
| Medium | 4 | 2.0% |
| Low | 0 | 0.0% |

**Quality Metrics (Confirmed Matches Only)**

- Average Composite Score: 0.943 ± 0.039
- Average SSIM: 0.981 ± 0.005
- Score range: 0.780 – 0.990

### Methodology Summary

#### Candidate Generation

**Step 1: Quality Filtering**
- Composite score formula: `0.6×SSIM + 0.2×(1−pHash/256) + 0.2×(ORB/max_ORB)`
- Threshold: composite score ≥ 0.3801 (75th percentile)
- Result: 10,695 → 875 candidates

**Step 2: Temporal Filtering**
- Applied ±5 frame window to remove sequential near-duplicates
- Selected top-N candidates by composite score, skipping temporally close frames
- Result: 875 → 204 candidates (−76.7%)

#### Manual Verification Protocol

**Match Criteria (Strict):** Exact same anatomical frame, same viewing angle, same visible structures (glottis, vocal folds, arytenoids), same phase of respiration/phonation, same timestamp.

**No Match Criteria:** Different anatomical views, different angles, sequential frames (even 0.1 seconds apart), different respiratory/phonation phases, any uncertainty about timestamp alignment.

**Conservative Approach:** When uncertain → NO MATCH.

**Confidence Levels:**
- **High:** Decision immediately obvious; >95% expected inter-annotator agreement
- **Medium:** Minor uncertainty; ~80–90% expected agreement
- **Low:** Significant uncertainty; <80% expected agreement (default: NO MATCH)

### Usage for Model Training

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
test_df  = df[df['Patient_ID'].isin(test_patients)]
```

**Recommended split:** 70% train, 15% validation, 15% test (stratify by patient).

```python
from sklearn.metrics import precision_score, recall_score, f1_score

precision = precision_score(y_test, y_pred)
recall    = recall_score(y_test, y_pred)
f1        = f1_score(y_test, y_pred)
```

---

## Notes on Field Provenance

All fields across both deliverable folders are the result of automated extraction or computation. Specifically:

- Clinical fields (`patient_name`, `visit_date`, `age`, `sex`, `instrument`, `procedure`, `indication`, `medication`, `report_images`) were parsed from PDF reports by a prior automated PyMuPDF extraction pipeline and stored in the two source metadata CSVs. They were not manually entered.
- Image classification fields (`is_report_snapshot`, `content_type`) and similarity scores (`best_composite_score`, `best_ssim`, etc.) were computed by the batch processing pipeline.
- The `pdf_identity_number` field was added during post-processing to document cases where the identity number printed inside a PDF differs from the folder-based `patient_id` due to a typographical error at source. The folder-based `patient_id` is used as the canonical identifier throughout.
- The manual annotation ground truth (`candidate_pairs_REVISED.csv`) is the only file in this repository containing human-labelled data.

