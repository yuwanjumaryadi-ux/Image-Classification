**Supplementary Research Materials**
**Article Title**
Feature Extraction and Partial Fine-Tuning for RealWaste Image Classification: A Three-Seed, Fixed-Partition Evaluation

**Authors**
Yuwan Jumaryadi, Umniy Salamah, Febryo Ponco Sulistyo, and Agustiawan.

**Overview**
This repository provides supplementary research materials supporting the reproducibility, transparency, and statistical auditability of the RealWaste image classification study using feature extraction and partial fine-tuning.

**Experimental Design**
Dataset: RealWaste
Number of images: 4,752
Number of classes: 9
Fixed stratified partition: 70:10:20
Partition seed: 42
Training seeds: 42, 52, and 62
CNN architectures: VGG16, VGG19, MobileNetV2, and InceptionV3
Training strategies: Feature Extraction (FE) and Partial Fine-Tuning (FT 20%)
Experimental configurations: Primary, No Augmentation, and No Dropout
Total stage-level evaluations: 72

**Experimental Output Files**
seed_level_results.csv
all_regularization_ablation_results.csv
paired_ablation_differences.csv
paired_seed_tests_exploratory.csv

**Statistical Reporting**
Statistical calculations use unrounded seed-level experimental outputs. Numerical values in the manuscript are rounded for presentation.

**Limitations**
The experimental findings are exploratory and conditional on one fixed dataset partition and three training seeds. The results do not establish generalization across alternative partitions, external datasets, or deployment environments.
