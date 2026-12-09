<p align="center">
  <img src="docs/FungiGrowthJ_banner.png"
       alt="FungiGrowthJ — ImageJ plugin for fungal colony growth analysis"
       width="100%">
</p>

# FungiGrowthJ

<p align="center">
  <strong>Reproducible image analysis of fungal colony growth in Fiji/ImageJ</strong>
</p>

<p align="center">
  From photographed Petri dishes to calibrated, reviewable, and traceable colony-level measurements.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Fiji%2FImageJ-plugin-2f7d4a?style=flat-square" alt="Fiji/ImageJ plugin">
  <img src="https://img.shields.io/badge/SingleImage-0.3.74-2f7d4a?style=flat-square" alt="Single Image version">
  <img src="https://img.shields.io/badge/Batch-0.2.25-2f7d4a?style=flat-square" alt="Batch version">
  <img src="https://img.shields.io/badge/Analysis-Python-3776AB?style=flat-square" alt="Python analysis">
  <img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="MIT License">
  <a href="https://doi.org/10.5281/zenodo.25013328">
    <img src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25013328-blue?style=flat-square" alt="DOI">
  </a>
</p>

---

## Overview

**FungiGrowthJ** is an open-source workflow for reproducible image-based measurement of fungal colony growth from digital photographs of Petri dishes.

The Fiji/ImageJ plugin combines automated image processing with explicit human review. It identifies the usable agar region, generates a binary detection mask, proposes colony regions of interest (ROIs), calculates geometric and spatial measurements, and exports image-level results together with review and edit-provenance information.

FungiGrowthJ is designed for experiments in which the same biological replicate is photographed repeatedly over time. Its outputs can be organized by experiment, strain, replicate, and date for downstream longitudinal analysis.

> **Core principle:** automate repetitive image processing without hiding scientific decisions.

FungiGrowthJ separates image measurement from biological interpretation. The plugin produces reviewed image-level measurements; the separate **Biological Analysis Notebook** performs temporal aggregation, replicate-level summaries, statistical analysis, visualization, and multivariate analysis.

## Main capabilities

### Image processing and colony detection

- Spatial calibration from known distances.
- Representative agar sampling.
- Interactive agar ROI detection and confirmation.
- Binary detection-mask generation and preprocessing.
- Conservative gap closure.
- Optional manual cleaning of dark artifacts in the detection mask.
- Detection of candidate colony objects.
- Enhanced partitioning of touching or connected colonies.
- Detection of very small or point-like candidates for explicit review.
- Optional exclusion of objects touching the agar boundary.

### Human review and correction

FungiGrowthJ keeps the final biological decision under user control. Detected objects can be:

- accepted as proposed;
- confirmed as central colonies (`CEN`);
- confirmed as satellite colonies (`SAT`);
- ignored (`IGN`);
- deferred (`DEF`);
- manually edited;
- replaced with a manually drawn ROI;
- corrected using **Cut / Trim**;
- split into multiple colony ROIs.

Manual interventions are preserved through review and edit-trace fields, including parent/child relationships for split and cut operations. The original photograph is not modified by these operations.

### Quantitative outputs

For each measured colony ROI, FungiGrowthJ can export:

- area and perimeter;
- equivalent radius and diameter;
- major/minor axes and radii;
- Feret measurements and angle;
- centroid coordinates;
- distance to plate center;
- distance to the central colony;
- distance to the inoculation origin, when recorded;
- circularity;
- aspect ratio;
- eccentricity;
- solidity;
- convexity;
- ellipse angle;
- plate occupancy.

The output table also contains biological classification, review state, revision, and traceability metadata.

---

## Workflow

```text
Petri-dish photograph
        │
        ▼
Spatial calibration
        │
        ▼
Representative agar sample
        │
        ▼
Agar ROI detection and confirmation
        │
        ▼
Detection mask and preprocessing
        │
        ├── optional dark-artifact cleaning
        └── optional touching-colony partition
        │
        ▼
Candidate colony detection
        │
        ▼
Human review and classification
        │
        ├── accept / CEN / SAT / ignore / defer
        ├── manual ROI replacement
        ├── Cut / Trim
        └── Split ROI
        │
        ▼
Image-level measurements and traceability
        │
        ▼
CSV export
        │
        ▼
Biological Analysis Notebook
        │
        ├── longitudinal aggregation
        ├── replicate-level growth summaries
        ├── central / satellite / global composition
        ├── morphology
        ├── statistical comparisons
        ├── PCA
        └── hierarchical clustering
```

## Measurement and biological analysis are separate steps

FungiGrowthJ is the **image-measurement layer**. It answers questions such as:

- Where is each detected colony?
- What is its area, perimeter, shape, and spatial position?
- Was the ROI automatically detected, edited, cut, split, or manually replaced?
- Was the object classified as `CEN`, `SAT`, `IGN`, or another review category?

The Biological Analysis Notebook is the **downstream analysis layer**. It addresses questions such as:

- How does colony area change over time?
- What is the observed growth rate of each replicate?
- How much of the total measured area is contributed by satellite colonies?
- How do strains or experimental conditions differ in morphology?
- How similar are samples in multivariate phenotype space?

This separation keeps image processing, biological aggregation, and statistical interpretation independently reproducible.

**Longitudinal scope.** FungiGrowthJ generates colony-level measurements for each image. Longitudinal summaries are built by organizing those image-level results by experiment, strain, replicate, and date. The workflow does not claim to maintain persistent object identity for each individual ROI across successive photographs.

---

## Output data model

FungiGrowthJ exports an **object-level** table. A single photograph can therefore produce several rows:

```text
image
 ├── CEN
 ├── SAT
 ├── SAT
 └── IGN
```

### Biological classification

Use `final_type` to determine biological inclusion.

| `final_type` | Meaning | Biological use |
|---|---|---|
| `CEN` | Confirmed central colony | Retain |
| `SAT` | Confirmed satellite colony | Retain |
| `IGN` | Ignored object | Exclude from biological summaries |
| `DEF` | Deferred review | Do not treat as confirmed |
| `UNR` | Unreviewed | Do not treat as confirmed |
| `UNK` | Unknown or unrecognized | Inspect before use |

**Important:** do not use `review_code` as the main biological filter. `review_code` records what happened during review or editing; it does not determine biological inclusion by itself.

For example, a valid central colony may have:

```text
final_type = CEN
review_code = MAN_CONF
```

or:

```text
final_type = CEN
review_code = ROI_CUT
```

The review or edit history does not by itself determine whether a biological object should be retained.

---

## Traceability by design

FungiGrowthJ is designed so that manual intervention does not disappear into an opaque final measurement.

Relevant provenance fields include:

```text
analysis_revision
parent_object_id
edit_operation
roi_source
final_type
review_status
review_flag
review_code
review_note
edited_manually
software_version
```

These fields help distinguish:

- an automatically detected colony;
- a manually confirmed classification;
- an edited ROI;
- a manually replaced ROI;
- a colony produced by splitting a merged object;
- a fragment discarded after Cut / Trim;
- an object retained but flagged for review.

The original photograph remains unchanged, allowing the final measurement to be re-evaluated against the source image.

---

## Longitudinal experiments

The recommended experiment organization is:

```text
Experiment/
└── Strain/
    └── Replicate/
        └── YYYYMMDD/
            └── image.jpg
```

The Batch workflow processes images within an experiment structure and preserves experiment-level state. It supports interruption, restart, review, and recovery.

Typical processing states include:

```text
PENDING
IN_PROGRESS
COMPLETED
ERROR
REVIEW
INTERRUPTED
SKIPPED
TRAVERSED
```

A missing photograph is an unavailable observation; it must not be interpreted automatically as zero growth.

---

## Biological Analysis Notebook

The repository also contains the **FungiGrowthJ Biological Analysis Notebook**, a separate Python notebook for downstream analysis of FungiGrowthJ result files.

The notebook:

1. loads result CSV files from a ZIP archive;
2. normalizes experimental metadata;
3. resolves repeated revisions of the same image;
4. identifies the central colony using the explicit FungiGrowthJ classification;
5. builds date-level and replicate-level summaries;
6. calculates observed growth rates and endpoints;
7. summarizes central, satellite, and global colony composition;
8. analyzes morphology;
9. performs omnibus and exploratory pairwise comparisons;
10. generates PCA and hierarchical clustering;
11. exports tables, figures, and a standalone HTML report.

The notebook does **not** infer the central colony from size or position. The biological classification comes from the FungiGrowthJ output.

Growth rates are descriptive linear slopes over the observed interval; the notebook does not fit exponential, logistic, Gompertz, Richards, or other mechanistic growth models.

Satellite count is interpreted as a measure of **identifiable/separable satellite colonies**, not necessarily as a direct count of biological propagules.

---

## Repository structure

```text
FungiGrowthJ/
├── LICENSE
├── CITATION.cff
├── README.md
├── plugin/
│   ├── FungiGrowthJ.js
│   └── modules/
│       ├── FGJ_Batch.js
│       ├── FGJ_Common.js
│       ├── FGJ_ExperimentManager.js
│       ├── FGJ_SingleImage.js
│       └── FGJ_UI.js
├── docs/
│   ├── FungiGrowthJ_banner.png
│   ├── FungiGrowthJ_User_Manual_EN.html
│   └── FungiGrowthJ_User_Manual_ES.html
└── notebook/
    ├── FungiGrowthJ_Biological_Report.ipynb
    └── FungiGrowthJ_Biological_Analysis_Notebook_User_Manual_EN.html
```

The public documentation is primarily written in English. A Spanish version of the main FungiGrowthJ user manual is also provided.

---

## Getting started

### 1. Install Fiji/ImageJ

FungiGrowthJ is designed to run within Fiji/ImageJ.

### 2. Install the plugin

Place the FungiGrowthJ launcher and module files in the Fiji plugins structure described in the user manual.

The user entry point is:

```text
FungiGrowthJ.js
```

### 3. Organize the experiment

Use a stable hierarchy:

```text
strain → replicate → date → image
```

Dates should use the format:

```text
YYYYMMDD
```

### 4. Analyze images

Use **Single Image** for individual analysis or testing, and **Batch** for experiments with multiple images and repeated observations.

### 5. Review the detections

Automatic proposals are not equivalent to final biological classification. Review important objects, especially very small, touching, low-circularity, or manually corrected ROIs.

### 6. Analyze exported results

Use the Biological Analysis Notebook for temporal aggregation, replicate-level summaries, statistics, figures, PCA, clustering, and report generation.

---

## Documentation

### FungiGrowthJ User Manual

- **English:** [`docs/FungiGrowthJ_User_Manual_EN.html`](docs/FungiGrowthJ_User_Manual_EN.html)
- **Español:** [`docs/FungiGrowthJ_User_Manual_ES.html`](docs/FungiGrowthJ_User_Manual_ES.html)

The manual covers installation, image acquisition, calibration, agar ROI detection, detection settings, artifact cleaning, touching-colony partition, colony detection, ROI review, manual correction, Cut / Trim, Split ROI, Batch/restart, exported variables, filtering rules, troubleshooting, and reproducibility.

### Biological Analysis Notebook

- [Notebook user manual](notebook/FungiGrowthJ_Biological_Analysis_Notebook_User_Manual_EN.html)
- [Biological Analysis Notebook](notebook/FungiGrowthJ_Biological_Report.ipynb)

---

## Current software versions

### FungiGrowthJ Single Image — `0.3.74`

The documented release includes:

- calibrated measurements;
- interactive agar ROI selection;
- binary detection-mask preprocessing;
- optional manual dark-artifact cleaning;
- enhanced touching-colony partition;
- very-small candidate detection for explicit review;
- ROI review and classification;
- manual ROI replacement;
- Cut / Trim;
- Split ROI;
- persistent review and traceability information.

### FungiGrowthJ Batch — `0.2.25`

The documented Batch workflow adds:

- structured experiment processing;
- persistent project state;
- restart and recovery;
- image-level result persistence;
- workflow status tracking;
- review of unresolved observations.

---

## Reproducibility

A reproducible analysis should retain together:

- the original photographs;
- the exact FungiGrowthJ version;
- the result CSV files;
- calibration information;
- relevant detection settings;
- manual correction history;
- parent/child traceability;
- Batch state and logs;
- the exact Biological Analysis Notebook version;
- generated tables and figures;
- the standalone HTML report.

This information helps distinguish biological changes from changes introduced by image analysis or downstream processing.

---

## Citing FungiGrowthJ

FungiGrowthJ is research software and can be cited independently of a journal article.

The preferred citation metadata are provided in [`CITATION.cff`](CITATION.cff). GitHub uses this file to display a **Cite this repository** option and generate citation formats such as APA and BibTeX.

FungiGrowthJ is archived through Zenodo so that each GitHub release is preserved as a citable software version:

- **Concept DOI (all versions):** [10.5281/zenodo.25013328](https://doi.org/10.5281/zenodo.25013328)

[![DOI](https://zenodo.org/badge/github/1395516761.svg)](https://doi.org/10.5281/zenodo.25013328).

For reproducibility, cite the **version-specific DOI** corresponding to the exact release used in your work (available on the Zenodo record page). Zenodo also provides the **concept DOI** above, which always resolves to the latest archived version of the software.

---

## License

FungiGrowthJ is released under the MIT License. See the [LICENSE](LICENSE) file for the full license text.

---

<p align="center">
  <em>FungiGrowthJ — making fungal growth measurements traceable, reviewable, and reproducible.</em>
</p>
