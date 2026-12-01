# INSign: Indian Traffic Sign Dataset

### A Benchmark Indian Traffic Sign Dataset for Detection and Recognition under Diverse Road Conditions

**INSign** is an IRC:67--2022-compliant Indian traffic sign dataset
developed to support traffic sign detection and recognition under
diverse Indian roadway conditions using deep learning and computer
vision.

The project focuses on developing a representative Indian traffic sign
benchmark and evaluating state-of-the-art object detection
architectures, including YOLO, Faster R-CNN, and RT-DETR.

------------------------------------------------------------------------

## Research Highlights

-   Development of an Indian traffic sign dataset based on IRC:67--2022.
-   Real-world data collection across approximately **297 km** of
    surveyed road corridors.
-   Dataset refinement through taxonomy standardization, annotation
    quality auditing, bounding-box refinement, and class balancing.
-   Benchmarking of six object detection models.
-   Comprehensive error analysis of YOLOv11m-P2.

## Dataset Overview

  Parameter                Details
  ------------------------ --------------
  Dataset name             INSign
  Standard                 IRC:67--2022
  Total images             3,530
  Traffic sign instances   5,064
  Traffic sign classes     63
  Training images          2,756
  Validation images        387
  Testing images           387
  Survey coverage          297 km

The dataset includes regulatory, cautionary, informatory, independent,
and non-standard traffic sign categories.

## Data Collection

Real-world traffic data were collected using an instrumented survey
vehicle equipped with a Racelogic VBOX Video HD2 system, dual 1080p
cameras, and a 10 Hz GPS receiver.

Three survey phases covered different roadway and environmental
conditions:

-   Phase 1: 33 km -- Haridwar Road under rainy conditions.
-   Phase 2: 21.6 km -- NH-344 Roorkee Bypass under clear weather.
-   Phase 3: 242 km -- NH-344/NH-307 corridor towards Dehradun under
    varying illumination conditions.

Video frames were extracted at 3 frames per second using a custom
OpenCV-based Python utility developed with PyQt6.

## Dataset Preparation

The dataset preparation workflow included:

1.  Video frame extraction.
2.  IRC:67--2022 taxonomy development.
3.  Traffic sign annotation and human-in-the-loop quality auditing.
4.  Bounding-box refinement and duplicate removal.
5.  Photometric augmentation and class balancing.

Photometric augmentation covered:

-   Night and dusk conditions.
-   Fog.
-   Sun glare.
-   Cloudy conditions.

## Model Benchmarking

Six object detection architectures were evaluated:

-   Faster R-CNN
-   RT-DETR
-   YOLOv8m
-   YOLOv11m
-   YOLOv8m-P2
-   YOLOv11m-P2

### Performance Comparison

  -------------------------------------------------------------------------------------
  Model                Precision       Recall     F1-score     mAP@0.50   mAP@0.50:0.95
  ----------------- ------------ ------------ ------------ ------------ ---------------
  Faster R-CNN            0.8237       0.9006       0.8436       0.9312          0.7519

  RT-DETR                 0.7526       0.8674       0.8509       0.9122          0.7079

  YOLOv8m                 0.8967       0.9103       0.9034       0.9470          0.7581

  YOLOv11m                0.9125       0.9218       0.9171       0.9537          0.7654

  YOLOv8m-P2              0.9175       0.8562       0.8858       0.9351          0.7718

  **YOLOv11m-P2**     **0.8759**   **0.9019**   **0.8887**   **0.9649**      **0.8014**
  -------------------------------------------------------------------------------------

**Key result:** YOLOv11m-P2 achieved the highest mAP@0.50 (0.9649) and
mAP@0.50:0.95 (0.8014), while YOLOv11m achieved the highest F1-score
(0.9171).

## Error Analysis

A Python-based Traffic Sign Detection and Recognition (TSDR) Error
Analysis Dashboard was developed to investigate YOLOv11m-P2 prediction
errors.

The analysis includes:

-   True Positive, False Positive, and False Negative analysis.
-   Classification, localization, duplicate, and background errors.
-   Class-wise confusion matrix.
-   Object-size-based detection analysis.
-   Qualitative examination of challenging detection cases.

The test-set evaluation identified small and distant traffic signs,
background clutter, class imbalance, and visually similar traffic sign
categories as major challenges.

## Applications

The developed dataset and benchmark can support research and development
in:

-   Intelligent Transportation Systems (ITS).
-   Advanced Driver Assistance Systems (ADAS).
-   Autonomous driving and vehicle perception.
-   Traffic sign inventory and road asset management.
-   Road safety monitoring.
-   AI-based digital road infrastructure management.

## Future Research Directions

Future work will explore:

-   Geographic expansion and additional environmental conditions.
-   Improved detection of underrepresented traffic sign classes.
-   OCR-based recognition of text-oriented signs.
-   Hard-negative mining and active learning.
-   Traffic sign condition assessment.
-   Edge deployment and lightweight detection systems.
-   GIS-enabled roadway asset inventory.

## Research Publications

**Paper title:**\
*INSign: A Benchmark Indian Traffic Sign Dataset for Detection and
Recognition under Diverse Road Conditions.*

**Research event:** TPMDC 2026 -- Poster Presentation.

**Authors:** - Rakesh Patel - Sachitanand Kumar - Snehlata Kumari -
Dhivya Bharathi

**Affiliations:** - Centre for Transportation Systems (CTRANS), IIT
Roorkee. - Indian Institute of Technology (BHU), Varanasi. - Silicon
University, Odisha.

## Repository Contents

The repository is intended to organize the research materials:

``` text
INSign-Indian-Traffic-Sign-Dataset/
│
├── README.md
├── paper/
│   └── INSign_Research_Paper.pdf
│
├── poster/
│   └── INSign_Research_Poster.pdf
│
├── dashboard/
│   └── index.html
│
├── figures/
│   ├── methodology.png
│   ├── model_performance.png
│   └── confusion_matrix.png
│
└── LICENSE
```

*Add files and folders as they become available. The structure above is
a suggested organization, not a claim that all materials are currently
included.*

## Acknowledgements

The authors gratefully acknowledge the financial support provided by the
Indian Institute of Technology Roorkee through the Faculty Initiation
Grant (FIG), Grant No. **ITR/SRIC/2662/FIG.10.1048**.

The authors also acknowledge the facilities and support provided by the
iTrans Laboratory, Centre for Transportation Systems (CTRANS), IIT
Roorkee.

## Citation

If you refer to this research, please cite the paper:

``` text
Patel, R., Kumar, S., Kumari, S., and Bharathi, D.
INSign: A Benchmark Indian Traffic Sign Dataset for
Detection and Recognition under Diverse Road Conditions.
TPMDC 2026.
```

## License and Dataset Availability

Dataset and source-code availability details will be added when public
release arrangements are finalized.

For research collaboration and further information, please refer to the
research paper and contact the corresponding authors.

------------------------------------------------------------------------

**Research Area:** Computer Vision \| Deep Learning \| Traffic Sign
Detection \| Intelligent Transportation Systems \| Road Safety

**Developed at:** Centre for Transportation Systems (CTRANS), IIT
Roorkee, India.
