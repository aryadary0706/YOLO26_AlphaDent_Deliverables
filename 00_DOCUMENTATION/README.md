# YOLO26 AlphaDent - Research Deliverables

## 1. Project Overview

Model: YOLO26n-seg
Task: Instance Segmentation
Dataset: AlphaDent
Number of Classes: 9

Dataset source:
https://zenodo.org/records/16582489

Model framework:
Ultralytics YOLO26

## 2. Dataset

Original dataset:
02_ORIGINAL_DATASET/

Clean dataset:
03_CLEAN_DATASET/

Dataset distribution:
- Training images: 1,237
- Validation images: 83
- Test images: 135

Test images do not have ground-truth labels in the supplied dataset.
Therefore, test inference is for qualitative inspection only.

## 3. Data Preprocessing

- Original dataset preserved.
- Clean working dataset created separately.
- 32 invalid polygon annotation rows excluded:
  - Training: 31
  - Validation: 1
- 28 image files affected.
- Images retained because they contained other valid annotations.
- All remaining polygons passed the structural and geometric checks
  performed in the project notebook.

Patient split inspection:
- Training patient IDs: 271
- Validation patient IDs: 22
- Overlapping IDs: 0

Patient ID inspection was based on the filename prefix.
Confirm the prefix-to-patient mapping against the dataset documentation.

See cleaning_report.csv for excluded annotation details.

## 4. Training Configuration

Model: YOLO26n-seg
Pretrained weights: yolo26n-seg.pt (COCO)
Epochs: 100
Patience: 0
Image size: 640
Batch size: 4
Device: NVIDIA RTX 3080 Ti
AMP: True
Seed: 42
Deterministic: True

See args.yaml for the recorded training arguments.

## 5. Best Checkpoint Evaluation

Evaluation checkpoint: best.pt
Evaluation split: Validation
Validation images: 83
Ground-truth instances: 871

Mask Precision: 0.512904
Mask Recall: 0.386553
Mask mAP50: 0.398318
Mask mAP50-95: 0.233193

See:
- best_checkpoint_metrics.csv
- per_class_metrics.csv

## 6. Model Files

05_FINAL_MODEL/
- best.pt: Best checkpoint selected during training.
- last.pt: Last checkpoint from the 100-epoch run.
- args.yaml: Training configuration.
- results.csv: Epoch-by-epoch metrics.

## 7. Experiments

04_TRAINING_EXPERIMENTS/

Contains the smoke test, early-stopped experiment,
fixed-100-epoch experiment, and best-checkpoint validation outputs.

## 8. Important Evaluation Limitations

- Best checkpoint metrics were measured on the validation split.
- The same validation split was used for checkpoint selection.
- The supplied test split has no ground-truth labels.
- Test-set quantitative mAP cannot be calculated without annotations.
- This project is an experimental computer-vision screening prototype,
  not a clinical diagnostic system.

## 9. Notebook

01_NOTEBOOK/YOLO26_AlphaDent_Training.ipynb

Contains the local training, preprocessing, evaluation,
and inference workflow.

## 10. Reproducibility

See requirements.txt and environment_info.txt.

Original dataset and cleaned dataset are both included.
The original dataset was not modified by the cleaning process.